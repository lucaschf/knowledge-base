# Orçamento de tempo em chamadas externas

Retry, backoff e timeout costumam morar no cliente HTTP, com números fixos: três tentativas, 30 segundos. O problema é que o cliente não sabe quem está chamando. Um lote noturno pode esperar um minuto pelo provider. Uma tela com alguém olhando, não.

A saída é dividir o problema em duas perguntas, cada uma com um dono:

| Pergunta | Quem responde |
|---|---|
| O que o provider pediu? (`429`, `Retry-After`, `5xx`) | A [ACL](acl.md), que conhece o protocolo |
| Quanto tempo vale a pena esperar? | Quem iniciou o trabalho, que conhece o contexto |

É a mesma regra da ACL aplicada ao tempo: a borda traduz, não decide.

## Como funciona

Quem inicia o trabalho declara um orçamento. A borda consulta o que sobrou antes de cada espera, de cada nova tentativa e de cada chamada.

No HomeFlix, o enriquecimento em massa declara o orçamento de cada item:

```python
async with deadline(self.ITEM_BUDGET_SECONDS):  # 60 s
    result = await enrich_fn(EnrichMediaInput(media_id=media_id, force=force))
```

E o cliente do TMDB só espera se a espera **mais uma chamada inteira** couberem no que resta:

```python
def _wait_fits(seconds: float) -> bool:
    remaining = remaining_seconds()
    return remaining is not None and seconds + _CALL_TOTAL_SECONDS <= remaining
```

O `remaining is not None` carrega uma decisão: **sem orçamento declarado, ninguém espera nem tenta de novo.** Uma rota interativa, que não declara nada, falha rápido. Esperar é o que precisa ser pedido.

Código completo: [orçamento](https://github.com/lucaschf/homeflix/blob/develop/src/building_blocks/application/deadline.py), [cliente do TMDB](https://github.com/lucaschf/homeflix/blob/develop/src/modules/metadata/infrastructure/tmdb_client.py) e [ADR-038](https://github.com/lucaschf/homeflix/blob/develop/docs/adr/ADR-038-provider-call-budget-and-rate-limit.md).

## O orçamento limita a espera, não cancela o trabalho

A primeira versão desse desenho envolvia o item inteiro num `asyncio.timeout`. A revisão mostrou o defeito: o cancelamento não escolhe onde cai. Ele podia interromper o trabalho entre o commit e a publicação do evento, deixando um título salvo que nenhum outro contexto ficaria sabendo.

Por isso o orçamento só limita o tempo gasto com o provider. O preço é explícito: trabalho local lento, como o banco, não é cortado por ele.

## `Retry-After` fala do provider, não da requisição

Um `429` não diz "esta chamada falhou". Diz "pare de me chamar por um tempo", e isso vale para todos que usam a mesma credencial. Se só o lote pausar, as outras rotas continuam batendo no provider.

A solução é um portão compartilhado por cliente: o primeiro `429` fecha, e os demais nem enviam. Cada um decide, pelo próprio orçamento, se espera reabrir ou desiste.

## Armadilhas

- **Timeout por fase não é teto.** No httpx, `timeout=30.0` limita cada fase separadamente, e o limite de leitura conta o intervalo entre dois pedaços da resposta. Um servidor que manda um byte a cada 29 segundos nunca estoura. Para ter um teto, limite a chamada inteira.
- **Transação aberta durante a espera.** Se a chamada acontece dentro da transação, uma espera de 60 segundos segura uma conexão do banco por 60 segundos. Leia, feche, chame o provider, abra outra transação e releia antes de gravar.
- **Orçamento esgotado tratado como falha parcial.** Pular uma tradução opcional porque o provider falhou é aceitável. Pular porque o tempo acabou grava um resultado incompleto que ninguém vai refazer. Os dois casos precisam de erros diferentes.
- **Lote que insiste.** Depois de um `429` que não cabe no orçamento, ou de várias falhas seguidas, o lote deve parar e deixar o resto para a próxima execução. Seguir em frente só transforma cada item restante em erro.

!!! note "Quando não vale a pena"
    Se o sistema só tem chamadas interativas, um teto por chamada e nenhuma nova tentativa já resolvem. O orçamento se paga quando o **mesmo cliente** atende chamadores com paciências diferentes.

## O custo

No HomeFlix, o orçamento viaja num `ContextVar`, e não num parâmetro. Isso poupa os 13 métodos da porta de carregar um valor que só a infraestrutura lê, mas torna o comportamento implícito: quem lê o cliente precisa saber que ele depende de quem chamou. E o portão vive na memória do processo, então com mais de um worker cada um teria o seu.

## Relacionados

- [Anti-Corruption Layer](acl.md) — a borda que conhece o protocolo do provider
- [Os 8 eixos de auditoria](acl-eixos.md) — o eixo 8 trata da tradução de erro que este padrão usa
- [Eventos entre contextos](eventos-entre-contextos.md) — por que cancelar entre o commit e a publicação perde o evento
- [Decisões que valem a leitura](../estudos-de-caso/homeflix/decisoes.md)
