# Equipe — LIMIO

> Cards, status e responsáveis do Jira (projeto ETI) em **19/11/2026**. Horas por pessoa medidas pelo **Clockify** de cada integrante até **30/11/2026**, com cerimônias e dailies: o time soma **936,28 h**. A Sprint 7 estava prevista para terminar em 21/11; o time usou a folga de contingência e seguiu fechando cards até 26/11 (último lançamento no Clockify). Cerimônias e decisões completas na página [Gestão de Equipe](https://kaueamaral96.atlassian.net/wiki/spaces/~71202081061b4b9b5c4bbea63b29ec57d232c6/pages/2981889) do Confluence.

## Integrantes e papéis

| Integrante | Papel oficial | GitHub |
| --- | --- | --- |
| Kauê | Product Owner e Frontend | [@KaueAmaral](https://github.com/KaueAmaral) |
| Augusto | Backend e Tech Lead | [@Agkso](https://github.com/Agkso) |
| Andrey | Backend | [@andreyindras](https://github.com/andreyindras) |
| Gabriel | Backend | [@gabrielssena](https://github.com/gabrielssena) |
| Victor | Frontend | [@VictorHugoRod](https://github.com/VictorHugoRod) |

A composição oficial do time não muda até o fim do período letivo. As funções podem rotacionar para destravar tarefas:

- **Sprint 5:** Augusto passou a acumular o papel de Tech Lead; Gabriel assumiu o back-end do painel do Empregador, no módulo `anuncio` (ETI-52).
- **Sprint 7:** Augusto assumiu o deploy de produção e a publicação na Play Store (ETI-123 e ETI-124), a remoção do SMS (ETI-134 e ETI-135) e o back-end da assinatura GOLD (ETI-81, ETI-83 e ETI-85); Kauê desenhou a área do admin no Figma (ETI-137) e ficou com o front-end das notificações, da moderação e do admin.
- **Documentação (agosto e setembro):** quem é de código também trabalhou nos documentos. Exemplos: Andrey no diagrama de atividade (ETI-18), Gabriel no diagrama de classes (ETI-9) e nos Termos de Uso (ETI-21), Victor nos casos de uso (ETI-8, ETI-17).

## Como ligar uma issue ao código

| Onde | Como identificar |
| --- | --- |
| Jira | Cada tarefa é um card `ETI-<número>`, com responsável e critérios de aceitação. Cards de código vêm em pares `[BACK-END]` e `[FRONT-END]`, com a tag do módulo no título (ex.: `[anuncio]`). |
| Branch | `feature/<número do card>` (ex.: `feature/60` para o ETI-60). |
| Pull request | Aberto da branch para a `develop`, com aprovação obrigatória de um dono do código (`.github/CODEOWNERS`). |
| Documentação no código | Cada módulo da API tem `docs/features/TICKET-<número>-<descrição>.md`, com a regra pedida e a decisão técnica tomada. |

## Horas por pessoa

Soma do Clockify de cada integrante até 30/11, incluindo os cards fechados na folga de contingência depois do fim previsto da Sprint 7 (21/11): horas nos cards, lançamentos sem card e horas de cerimônias e dailies. Detalhe card a card em [`estimativa/horas-por-pessoa.csv`](estimativa/horas-por-pessoa.csv).

| Integrante | Cards com horas | Em cards | Sem card | Cerimônias e dailies | Total | % do total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Augusto | 28¹ | 150,26 h | 12,91 h | 36,83 h | 200,00 h | 21,4% |
| Andrey | 22 | 160,97 h | 0 h | 36,83 h | 197,80 h | 21,1% |
| Victor | 28¹ | 150,17 h | 0 h | 36,83 h | 187,00 h | 20,0% |
| Gabriel | 23 | 141,71 h | 0 h | 36,83 h | 178,54 h | 19,1% |
| Kauê | 42 | 136,11 h | 0 h | 36,83 h | 172,94 h | 18,5% |
| **Total** | | **739,22 h** | **12,91 h** | **184,15 h** | **936,28 h** | 100% |

> O Andrey usou dois workspaces no Clockify; as horas dele juntam os dois, contando uma vez só as entradas repetidas. O relatório do Augusto traz só o total de cada dia: as horas dele por card foram estimadas dividindo o dia entre os lançamentos, e as horas de outro projeto (UniDB1) foram excluídas. ¹ Victor e Augusto informaram o total até 30/11, já com cerimônias; as horas depois de 19/11 entram como "cards após 19/11", sem o detalhe por card, e a contagem de cards é a de 19/11. Andrey, Gabriel e Kauê vêm card a card do Clockify. Cerimônias e dailies seguem o calendário do time para todos (36,83 h por integrante), mesmo quando não foram lançadas no Clockify. Detalhes em [`estimativa/estimativa-horas.md`](estimativa/estimativa-horas.md).


**Horas no Clockify:** cada fim de sprint teve a Retrospective e Review (2,5 h) seguida da Planning da sprint seguinte (1,5 h). Somando a Planning da Sprint Inicial, são 24 h por integrante até a Planning da Sprint 7 (09/11). As dailies, de 10 minutos às 12:00 toda terça, quarta, quinta e domingo, somam 10,33 h por integrante até 19/11 (62 dailies). A Retrospective & Review da Sprint 7 (2,5 h) fecha o total em 26,5 h de cerimônias por integrante. A Sprint 7 estava prevista para terminar em 21/11; o time usou a folga de contingência e seguiu fechando cards até 26/11 (último lançamento no Clockify). Datas e horários em [`estimativa/estimativa-horas.md`](estimativa/estimativa-horas.md#cerimônias-e-dailies).
