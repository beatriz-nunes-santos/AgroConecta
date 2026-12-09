# Arquitetura conceitual

Proposta em três camadas, ainda sem implementação ou tecnologias definidas.

```mermaid
flowchart TD
 U[Produtor rural] <--> I[Interface e dashboard]
 I <--> A[Autenticação e regras de negócio]
 A <--> P[Plantio]
 A <--> E[Estoque]
 A <--> F[Financeiro]
 P <--> D[(Banco de dados)]
 E <--> D
 F <--> D
 D --> R[Relatórios]
 D --> N[Notificações]
 R --> I
 N --> I
```

## Retroalimentação
Plantio → colheita → estoque → venda → financeiro → planejamento de novo plantio.

## Tratamento de erros
Prever credenciais inválidas, campos obrigatórios ausentes, estoque insuficiente, valores inválidos e falhas de armazenamento.

## Evolução
Avaliar integração futura com Mini-BMS agrícola. Nenhuma integração está comprovada.
