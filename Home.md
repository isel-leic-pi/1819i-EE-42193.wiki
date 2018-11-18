
## _**Funcionalidades**_
___

| Descrição                              | Método | Path                                                        |
|:---------------------------------------|:-------|:------------------------------------------------------------|
| Lista das ligas                        | GET    | /foca/leagues                                               |
| Equipas de uma liga                    | GET    | /foca/leagues/_**:league_id**_                              |
| Lista de grupos favoritos              | GET    | /foca/favorites/groups                                      |
| Criar um grupo                         | POST   | /foca/favorites/groups                                      |
| Editar um grupo                        | PUT    | /foca/favorites/groups/_**:group_id**_                      |
| Detalhes de um grupo                   | GET    | /foca/favorites/groups/_**:group_id**_                      |
| Adicionar equipa a grupo               | PUT    | /foca/favorites/groups/_**:group_id**_/teams/_**:team_id**_ |
| Remover uma equipa de um grupo         | DELETE | /foca/favorites/groups/_**:group_id**_/teams/_**:team_id**_ |
| Obter os jogos das equipas de um grupo | GET    | /foca/favorites/groups/_**:group_id**_/matches              |