## <a name="top">**Available Endpoints:**</a>

| Description                                 | Method | Path                                                        |
|:--------------------------------------------|:-------|:------------------------------------------------------------|
| [List all leagues](#e1)                     | GET    | /foca/leagues                                               |
| [List teams from a league](#e2)             | GET    | /foca/leagues/{league_id}                             |
| [List groups of favorite teams](#e3)        | GET    | /foca/favorites/groups                                      |
| [Create group of favorite teams](#e4)       | POST   | /foca/favorites/groups                                      |
| [Edit a particular group](#e5)              | PUT    | /foca/favorites/groups/{group_id}                      |
| [Details of a particular group](#e6)        | GET    | /foca/favorites/groups/{group_id}                     |
| [Add team to a particular group](#e7)       | PUT    | /foca/favorites/groups/{group_id}/teams/{team_id}|
| [Remove team from a particular group](#e8)  | DELETE | /foca/favorites/groups/{group_id}/teams/{team_id} |
| [List matches of all teams of a group](#e9) | GET    | /foca/favorites/groups/{group_id}/matches              |

## **Endpoints' Details**

### <a name="e1"><span style="color:rgb(39,174,96)">GET</span> /foca/leagues</a>

&nbsp;&nbsp;&nbsp;&nbsp;Get the list of leagues available.

### Headers
<table>
<tr><td><b>Content-Type</b></td><td>string</td><td>required</td></tr>
</table>

**Default:** Content-Type: application/json

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| <span style="color:rgb(39,174,96)"> 200 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;TODO |  |
| <span style="color:rgb(229,32,32)"> 404 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;status_message<br>&nbsp;&nbsp;&nbsp;&nbsp;status_code |<br>string<br>integer |

[Back to top](#top)

---
### <a name="e2"><span style="color:rgb(39,174,96)">GET</span> /foca/leagues/{league_id}</a>

&nbsp;&nbsp;&nbsp;&nbsp;Get the detailed information about the league specified by `league_id`.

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
| <span style="color:rgb(39,174,96)"> 200 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;TODO |  |
| <span style="color:rgb(229,32,32)"> 404 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;status_message<br>&nbsp;&nbsp;&nbsp;&nbsp;status_code |<br>string<br>integer |

[Back to top](#top)

---
### <a name="e3"><span style="color:rgb(39,174,96)">GET</span> /foca/favorites/groups </a>

&nbsp;&nbsp;&nbsp;&nbsp;List all the groups of favorite teams.

### Responses
* **Content-Type:** application/json

| Status                                  | Schema |  Type |
|:---------------------------------------:|:-------|:----:|
| <span style="color:rgb(39,174,96)"> 200 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;TODO |  |
| <span style="color:rgb(229,32,32)"> 404 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;status_message<br>&nbsp;&nbsp;&nbsp;&nbsp;status_code |<br>string<br>integer |

[Back to top](#top)

---
### <a name="e4"><span style="color:rgb(226,173,0)">POST</span> /foca/favorites/groups </a>

&nbsp;&nbsp;&nbsp;&nbsp;Create a new group of favorite teams.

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
| <span style="color:rgb(39,174,96)"> 201 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;TODO |  |
| <span style="color:rgb(229,32,32)"> 404 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;status_message<br>&nbsp;&nbsp;&nbsp;&nbsp;status_code |<br>string<br>integer |

[Back to top](#top)

---
### <a name="e5"><span style="color:rgb(0,0,183)">PUT</span> /foca/favorites/groups/{group_id} </a>

&nbsp;&nbsp;&nbsp;&nbsp;Update a specific group of favorite teams given its id.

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
| <span style="color:rgb(39,174,96)"> 201 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;TODO |  |
| <span style="color:rgb(229,32,32)"> 404 | **object**<br>&nbsp;&nbsp;&nbsp;&nbsp;status_message<br>&nbsp;&nbsp;&nbsp;&nbsp;status_code |<br>string<br>integer |

[Back to top](#top)

---