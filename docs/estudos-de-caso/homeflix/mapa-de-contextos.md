# Mapa de contextos do HomeFlix

## Os onze contextos

A volatilidade abaixo é **medida**: commits por módulo nos seis meses até 1º de dezembro de 2026, contando só commits que não são merge. A classificação de Streaming e Metadata vem do [ADR-032](https://github.com/lucaschf/homeflix/blob/develop/docs/adr/ADR-032-decompose-media-into-subdomains.md); as demais são minhas, aplicando a [árvore de decisão](../../ddd-estrategico/subdominios.md).

| Contexto | Responsabilidade | Subdomínio | Commits (6 meses) |
|---|---|---|---|
| **Media catalog** | Filmes, séries, temporadas, episódios; busca, deduplicação | Core | 137 |
| **Collections** | Watchlist e listas personalizadas | Supporting | 24 |
| **Identity** | Usuários, perfis, sessões, controle de acesso | Supporting\*\* | 23 |
| **Settings** | Configurações de runtime persistidas em banco | Supporting | 23 |
| **Catalog requests** | Pedidos de inclusão de títulos e quem os segue | Supporting | 16 |
| **Streaming** | HLS, transcodificação, legendas por OCR | Generic | 12\* |
| **Watch progress** | Posição de reprodução por perfil, "continuar assistindo" | Generic | 12 |
| **Library** | Fontes de mídia (pastas) e regras de escaneamento | Supporting | 11 |
| **Metadata** | Integração com TMDB/OMDb, artwork | Supporting | 10\* |
| **Preferences** | Idioma, legendas, qualidade, comportamento entre episódios | Supporting | 9 |
| **Notifications** | Entrega de notificações por usuário | Generic | 7 |

\* Metadata e Streaming foram extraídos do catálogo em agosto de 2026, então seis meses de histórico ainda contam pouco para eles.

\*\* Autenticação em si é genérica, mas Identity também carrega regras específicas da casa — perfis com limite de idade e bibliotecas permitidas. É esse pedaço que o faz Supporting.

## O que os números dizem

**O catálogo concentra quase metade da mudança.** Somando os commits de cada módulo, `media` responde por 137 de 284 — cerca de 48%. É o core de fato, não só no rótulo. Esse foi o diagnóstico que levou ao ADR-032: um módulo de cerca de 40 mil linhas soldando subdomínios com volatilidades diferentes. A extração de Streaming e Metadata é a resposta — e os 12 e 10 commits deles mostram a mudança começando a sair do catálogo.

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

Fora do diagrama: todos os contextos autenticam pelo contrato publicado de Identity ([ADR-024](https://github.com/lucaschf/homeflix/blob/develop/docs/adr/ADR-024-published-presentation-contracts-cross-bc.md)), e o catálogo também lê de Streaming e Watch progress para montar suas telas, e implementa uma porta de Catalog requests que resolve títulos localizados. Media, Collections e Watch progress ainda consultam em Identity, por read port, o que o perfil pode ver ([ADR-035](https://github.com/lucaschf/homeflix/blob/develop/docs/adr/ADR-035-per-profile-maturity-gate.md)). E a Library pergunta ao catálogo quantos títulos cada fonte tem.

Reações entre contextos vão por eventos em processo:

| Evento | Publicado por | Tratado por |
|---|---|---|
| `MediaEnriched` | Media catalog | Catalog requests (fecha o pedido e notifica quem segue); o próprio catálogo (detecta duplicados) |
| `MovieMerged` | Media catalog | Watch progress, Collections |
| `MoviePromotedToSeries` | Media catalog | Watch progress, Collections |
| `MovieCompleted` | Watch progress | Collections (tira o filme da watchlist do perfil) |
| `UserDeleted` | Identity | Watch progress, Collections |

## Os pares que mudam juntos

Co-change nos mesmos seis meses — commits que tocaram mais de um módulo:

| Par | Commits juntos |
|---|---|
| Media + Settings | 14 |
| Identity + Media | 10 |
| Collections + Media | 9 |
| Catalog requests + Media | 9 |
| Media + Watch progress | 8 |
| Media + Streaming | 8 |

O par do topo é o mais interessante, e ele reaparece na [auditoria de acoplamento](auditoria-de-acoplamento.md): `media` importa value objects do domínio de `settings`, e os dois mudam juntos mais do que qualquer outro par.

## Relacionados

- [Subdomínios](../../ddd-estrategico/subdominios.md)
- [Context map](../../ddd-estrategico/context-map.md)
- [Eventos entre contextos](../../arquitetura-de-fronteiras/eventos-entre-contextos.md)
