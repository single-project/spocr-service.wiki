# Counterparties

## Get a single counterparty

**Request**

`GET /api/counterparties/:counterparty_id`

**Response**

```json
{
    "id": 1,
    "name": "Контрагент 1",
    "active": true,
    "version": 0
}
```

## List of counterparties

List all counterparties. You can use the filter query parameter to fetch issues:

`GET /api/counterparties`

**Parameters**

| Param  | Description  | Example |
|---|---|---|
| `q` | Search by part of name.  | ?q=manu|
| `active ` |  Sign that entity is active. Available values are `true/false/*`. Default value is `*`. | ?active=true |
| `page` | Page number | ?page=1 |
| `size` |  Page rows limit | ?size=100 |
| `sort` |  Sorting. Available values for the direction are `asc/desc`. | ?sort=id,asc |

**Response**

```json
{
    "content": [
        {
            "id": 1,
            "name": "Контагент1",
            "version": 0,
            "active": true
        },
        {
            "id": 10,
            "name": "Контагент10",
            "version": 0,
            "active": true
        },
        {
            "id": 2,
            "name": "Контагент2",
            "version": 0,
            "active": true
        },
        {
            "id": 3,
            "name": "Контагент3",
            "version": 0,
            "active": true
        },
        {
            "id": 4,
            "name": "Контагент4",
            "version": 0,
            "active": true
        }
    ],
    "totalPages": 2,
    "totalElements": 5,
    "numberOfElements": 5,
    "size": 5,
    "page": 0,
    "sort": "name: ASC"
}
```
## Add new Counterparty

`POST /api/counterparties`

```json
{
  "active": true,
  "name": "Новое Имя"
}
```
## Edit an Counterparty

`PATCH /api/counterparties/:counterparty_id`

**Request**

```json
{
  "name": "Новое Имя",
  "active": false,
  "version": 1
}
```