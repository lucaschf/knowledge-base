# Mapa de contextos do HomeFlix

## Os onze contextos

A volatilidade abaixo é **medida**: commits por módulo nos seis meses até janeiro de 2027 (julho a dezembro de 2026), contando só commits que não são merge. A classificação de Streaming e Metadata vem do [ADR-032](https://github.com/lucaschf/homeflix/blob/develop/docs/adr/ADR-032-decompose-media-into-subdomains.md); as demais são minhas, aplicando a [árvore de decisão](../../ddd-estrategico/subdominios.md).

| Contexto | Responsabilidade | Subdomínio | Commits (6 meses) |
|---|---|---|---|
| **Media catalog** | Filmes, séries, temporadas, episódios; busca, deduplicação | Core | 62 |
| **Identity** | Usuários, perfis, sessões, controle de acesso | Supporting\*\* | 16 |
| **Settings** | Configurações de runtime persistidas em banco | Supporting | 15 |
| **Collections** | Watchlist e listas personalizadas | Supporting | 13 |
| **Streaming** | HLS, transcodificação, legendas por OCR | Generic | 12\* |
| **Metadata** | Integração com TMDB/OMDb, artwork | Supporting | 10\* |
| **Preferences** | Idioma, legendas, qualidade, comportamento entre episódios | Supporting | 7 |
| **Watch progress** | Posição de reprodução por perfil, "continuar assistindo" | Generic | 5 |
| **Catalog requests** | Pedidos de inclusão de títulos e quem os segue | Supporting | 5 |
| **Notifications** | Entrega de notificações por usuário | Generic | 4 |
| **Library** | Fontes de mídia (pastas) e regras de escaneamento | Supporting | 4 |

\* Metadata e Streaming foram extraídos do catálogo em agosto de 2026, então seis meses de histórico ainda contam pouco para eles.

\*\* Autenticação em si é genérica, mas Identity também carrega regras específicas da casa — perfis com limite de idade e bibliotecas permitidas. É esse pedaço que o faz Supporting.

## O que os números dizem

**O catálogo ainda é onde a mudança se concentra.** Somando os commits de cada módulo, `media` responde por 62 de 153 — cerca de 40%, quase quatro vezes o segundo colocado. A fatia era de 51% no recorte de outubro; a queda vem da janela, que deixou de pegar os meses mais intensos do catálogo (abril a junho), e de um projeto mais quieto desde outubro. Continua sendo o core de fato, não só no rótulo. Esse foi o diagnóstico que levou ao ADR-032: um módulo de cerca de 40 mil linhas soldando subdomínios com volatilidades diferentes. A extração de Streaming e Metadata é a resposta — e os 12 e 10 commits deles mostram a mudança começando a sair do catálogo.

**Generic construído em casa é volátil.** Streaming é *Generic* — Jellyfin e Plex resolvem o mesmo problema. Mesmo assim, foi o subdomínio com mais commits concentrados dentro do catálogo antes da extração. É o exemplo usado em [Distance e volatility](../../acoplamento/distance-e-volatility.md): o rótulo descreve o negócio, o git descreve o custo.

## Quem depende de quem

Leituras síncronas (consumidor → provedor), apurando os imports reais entre módulos:

```mermaid
flowchart LR
    notifications["Notifications"] --> requests["Catalog requests"]
    collections["Collections"] --> progress["Watch progress"]
    collections --> media
    progress --> media
    requests --> media
    streaming["Streaming"] --> media["Media catalog"]
    streaming --> preferences["Preferences"]
    streaming --> settings["Settings"]
    media --> metadata["Metadata"]
    media --> library["Library"]
    media --> settings
```

Fora do diagrama: todos os contextos autenticam pelo contrato publicado de Identity ([ADR-024](https://github.com/lucaschf/homeflix/blob/develop/docs/adr/ADR-024-published-presentation-contracts-cross-bc.md)), e o catálogo também lê de Streaming, Library, Watch progress e Catalog requests para montar suas telas.

Reações entre contextos vão por eventos em processo:

| Evento | Publicado por | Tratado por |
|---|---|---|
| `MediaEnriched` | Media catalog | Catalog requests (fecha o pedido e notifica quem segue) |
| `MovieMerged` | Media catalog | Watch progress, Collections |
| `MoviePromotedToSeries` | Media catalog | Watch progress, Collections |
| `UserDeleted` | Identity | Watch progress, Collections |

## Os pares que mudam juntos

Co-change nos mesmos seis meses — commits que tocaram mais de um módulo:

| Par | Commits juntos |
|---|---|
| Media + Settings | 8 |
| Media + Streaming | 8 |
| Identity + Media | 5 |
| Collections + Media | 5 |
| Media + Metadata | 4 |
| Catalog requests + Media | 4 |

Os dois pares do topo empatam, mas contam histórias diferentes. Em Media + Streaming, três dos oito commits são a própria separação — as duas extrações do ADR-032 e a mudança dos helpers de ffmpeg para `building_blocks` —, ou seja, co-change de desacoplar; os demais são correções em jobs de scan e no cache de HLS que ainda tocavam os dois lados. Media + Settings é o que reaparece na [auditoria de acoplamento](auditoria-de-acoplamento.md): `media` importa value objects do domínio de `settings`, e os dois seguem mudando juntos.

## Relacionados

- [Subdomínios](../../ddd-estrategico/subdominios.md)
- [Context map](../../ddd-estrategico/context-map.md)
- [Eventos entre contextos](../../arquitetura-de-fronteiras/eventos-entre-contextos.md)
