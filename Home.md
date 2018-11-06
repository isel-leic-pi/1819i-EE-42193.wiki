
## _**Funcionalidades**_
___

| Descrição                              | Método | Path                                                   |
|:---------------------------------------|:-------|:-------------------------------------------------------|
| Lista das ligas                        | GET    | /leagues                                               |
| Equipas de uma liga                    | GET    | /leagues/_**:league_id**_                              |
| Lista de grupos favoritos              | GET    | /favorites/groups                                      |
| Criar um grupo                         | POST   | /favorites/groups                                      |
| Editar um grupo                        | PUT    | /favorites/groups/_**:group_id**_                      |
| Detalhes de um grupo                   | GET    | /favorites/groups/_**:group_id**_                      |
| Adicionar equipa a grupo               | PUT    | /favorites/groups/_**:group_id**_/teams/_**:team_id**_ |
| Remover uma equipa de um grupo         | DELETE | /favorites/groups/_**:group_id**_/teams/_**:team_id**_ |
| Obter os jogos das equipas de um grupo | GET    | /favorites/groups/_**:group_id**_/matches              |