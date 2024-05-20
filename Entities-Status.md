# Status usados em algumas entidades

|  VALUE  | NAME | DESCRIPTION | ENTITY |
| - | - | - | - |
| -10 | Trash | Quando um registro é excluido, onde na verdade ele é apenas alterado no banco de dados | * |
| -9 | Disabled | ? | * |
| -6 | RegistrationRejected | ? | `OpportunityAgentRelation` |
| <span style="border: 1px solid red; color:red">-5</span> | Registration | ? | `OpportunityAgentRelation` |
| -5 | Pending | ? | `SpaceRelation` || -2 | Invited | ? | `Agent` |
| -2 | Archived | ? | `Seal` |
| -1 | Related | ? | * |
| 0 | Draft | ? | * |
| 0 | Waiting | ? | `PermissionCachePending` |
| 1 | Enabled | Somente assim ele deve ser retornado nas consultas | * |
| 1 | Processing | ? | `PermissionCachePending` |