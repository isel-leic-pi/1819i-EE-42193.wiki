## <a name="top">**Available Endpoints:**</a>

| Description                                 | Method | Path                                              |
|:--------------------------------------------|:-------|:--------------------------------------------------|
| [List all leagues](#e1)                     | GET    | /foca/leagues                                     |
| [List teams from a league](#e2)             | GET    | /foca/leagues/{league_id}                         |
| [List groups of favorite teams](#e3)        | GET    | /foca/favorites/groups                            |
| [Create group of favorite teams](#e4)       | POST   | /foca/favorites/groups                            |
| [Edit a particular group](#e5)              | PUT    | /foca/favorites/groups/{group_id}                 |
| [Details of a particular group](#e6)        | GET    | /foca/favorites/groups/{group_id}                 |
| [Add team to a particular group](#e7)       | PUT    | /foca/favorites/groups/{group_id}/teams/{team_id} |
| [Remove team from a particular group](#e8)  | DELETE | /foca/favorites/groups/{group_id}/teams/{team_id} |
| [List matches of all teams of a group](#e9) | GET    | /foca/favorites/groups/{group_id}/matches         |

## **Endpoints' Details:**

## <a name="e1">GET /foca/leagues</a>

&nbsp; &nbsp; Get the list of leagues available.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; total_leagues <br>&nbsp; &nbsp; **leagues**<br>&nbsp; &nbsp; &nbsp; &nbsp; league_id <br>&nbsp; &nbsp; &nbsp; &nbsp; area <br>&nbsp; &nbsp; &nbsp; &nbsp; name |  <br>integer<br>array[object]<br>integer<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "total_leagues": 2,
    "leagues": [
        {
            "league_id": 2006,
            "area": "Africa",
            "name": "WC Qualification"
        },
        {
            "league_id": 2025,
            "area": "Argentina",
            "name": "Supercopa Argentina"
        }
    ]
}
```

[Back to top](#top)

---
### <a name="e2">GET /foca/leagues/{league_id}</a>

&nbsp; &nbsp; Get the detailed information about the league specified by `league_id`.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Path Parameters
<table>
<tr><td>league_id</td><td>integer</td><td>required</td></tr>
</table>

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; league_id <br>&nbsp; &nbsp; area <br>&nbsp; &nbsp; name <br>&nbsp; &nbsp; **current_season** <br>&nbsp; &nbsp; &nbsp; &nbsp; id <br>&nbsp; &nbsp; &nbsp; &nbsp; start_date <br>&nbsp; &nbsp; &nbsp; &nbsp; end_date |  <br>integer<br>string<br>string<br>object<br>integer<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "league_id": 2003,
    "area": "Netherlands",
    "name": "Eredivisie",
    "current_season": {
        "id": 156,
        "start_date": "2018-08-10",
        "end_date": "2019-05-12"
    }
}
```

[Back to top](#top)

---
### <a name="e3">GET /foca/favorites/groups </a>

&nbsp; &nbsp; List all the groups of favorite teams.

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; total_groups <br>&nbsp; &nbsp; **groups**<br>&nbsp; &nbsp; &nbsp; &nbsp; group_id <br>&nbsp; &nbsp; &nbsp; &nbsp; name <br>&nbsp; &nbsp; &nbsp; &nbsp; description <br>&nbsp; &nbsp; &nbsp; &nbsp; description |  <br>integer<br>array[object]<br>string<br>string<br>string<br>integer |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "total_groups": 2,
    "groups": [
        {
            "group_id": "fQ12345678eFV2B6FlqS",
            "name": "Example Group - Updated",
            "description": "Example group description - Updated",
            "teams_count": 2
        },
        {
            "group_id": "r6ysnmcBNosGXavWGACw",
            "name": "Random Group",
            "description": "Random group description",
            "teams_count": 2
        }
    ]
}
```

[Back to top](#top)

---
### <a name="e4">POST /foca/favorites/groups </a>

&nbsp; &nbsp; Create a new group of favorite teams.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Request Body
* **Content-Type:** application/json

<table>
<tr align="center"><td><b>name</b></td><td>string</td><td>required</td></tr>
<tr><td><b>description</b></td><td>integer</td><td>required</td></tr>
</table>

* **Example:**
```json
{
    "name" : "Portuguese Teams",
    "description" : "Group of my favorite teams from Portugal."
}
```

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 201 |  **object**<br>&nbsp; &nbsp; message<br>&nbsp; &nbsp; group_id |<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "message": "group created",
    "group_id": "i2y7qGcBTVLXbD8SUyY_"
}
```

[Back to top](#top)

---
### <a name="e5">PUT /foca/favorites/groups/{group_id} </a>

&nbsp; &nbsp; Update a specific group of favorite teams given its `group_id`.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Request Body
* **Content-Type:** application/json

<table>
<tr align="center"><td><b>name</b></td><td>string</td><td>required</td></tr>
<tr><td><b>description</b></td><td>integer</td><td>required</td></tr>
</table>

* **Example:**
```json
{
    "name" : "Portuguese Football Teams",
    "description" : "Group of my favorite football teams from Portugal."
}
```

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; message<br>&nbsp; &nbsp; group_id |<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "message": "group updated",
    "group_id": "i2y7qGcBTVLXbD8SUyY_"
}
```

[Back to top](#top)

---
### <a name="e6">GET /foca/favorites/groups/{group_id} </a>

&nbsp; &nbsp; Get the detailed information from the group of favorite teams specified by `group_id`.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; id <br>&nbsp; &nbsp; name <br>&nbsp; &nbsp; description <br>&nbsp; &nbsp; **teams** <br>&nbsp; &nbsp; &nbsp; &nbsp; id <br>&nbsp; &nbsp; &nbsp; &nbsp; name |  <br>string<br>string<br>string<br>array[object]<br>integer<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "id": "i2y7qGcBTVLXbD8SUyY_",
    "name": "Sexto Grupo",
    "description": "Descricao do sexto grupo",
    "teams": [
        {
            "name": "VfB Stuttgart",
            "id": 10
        }
    ]
}
```

[Back to top](#top)

---
### <a name="e7">PUT /foca/favorites/groups/{group_id}/teams/{team_id} </a>

&nbsp; &nbsp; Inserts a new team given its `team_id` in a specific group of favorite teams given its `group_id`.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; message<br>&nbsp; &nbsp; group_id |<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "message": "group updated",
    "group_id": "i2y7qGcBTVLXbD8SUyY_"
}
```

[Back to top](#top)

---
### <a name="e8">DELETE /foca/favorites/groups/{group_id}/teams/{team_id} </a>

&nbsp; &nbsp; Deletes a team given its `team_id` from a particular group of favorite teams given its `group_id`.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; message<br>&nbsp; &nbsp; group_id |<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "message": "group updated",
    "group_id": "i2y7qGcBTVLXbD8SUyY_"
}
```

[Back to top](#top)

---
### <a name="e9">GET /foca/favorites/groups/{group_id}/matches </a>

&nbsp; &nbsp; Lists all the matches from all the teams from the group specified by `group_id` between two dates.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Query String

<table>
<tr><td><b>dateFrom</b></td><td>date</td><td>required</td></tr>
<tr align="center"><td><b>dateTo</b></td><td>date</td><td>required</td></tr>
</table>

**Date Format:** YYYY-MM-DD

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| 200 | **object**<br>&nbsp; &nbsp; total_teams <br>&nbsp; &nbsp; **teams** <br>&nbsp; &nbsp; &nbsp; &nbsp; team_id <br>&nbsp; &nbsp; &nbsp; &nbsp; total_matches <br>&nbsp; &nbsp; &nbsp; &nbsp; **matches** <br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; match_id <br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; league_id <br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; date <br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; status <br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; home_team <br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; away_team |  <br>integer<br>array[object]<br>integer<br>integer<br>array[object]<br>integer<br>integer<br>string<br>string<br>string<br>string |
| 4XX<br>5XX | **object**<br>&nbsp; &nbsp; status_message<br>&nbsp; &nbsp; status_code |<br>string<br>integer |

* **Example:**
```json
{
    "total_teams": 1,
    "teams": [
        {
            "team_id": 10,
            "total_matches": 1,
            "matches": [
                {
                    "match_id": 235750,
                    "league_id": 2002,
                    "date": "2018-10-20T13:30:00Z",
                    "status": "FINISHED",
                    "home_team": "VfB Stuttgart",
                    "away_team": "BV Borussia 09 Dortmund"
                }
            ]
        }
    ]
}
```

[Back to top](#top)

---