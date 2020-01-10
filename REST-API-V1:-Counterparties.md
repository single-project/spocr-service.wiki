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
            "version": 0,
            "id": 1,
            "name": "Контагент1",
            "active": true
        },
        {
            "version": 0,
            "id": 10,
            "name": "Контагент10",
            "active": true
        },
        {
            "version": 0,
            "id": 2,
            "name": "Контагент2",
            "active": true
        },
        {
            "version": 0,
            "id": 3,
            "name": "Контагент3",
            "active": true
        },
        {
            "version": 0,
            "id": 4,
            "name": "Контагент4",
            "active": true
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "offset": 0,
        "pageSize": 5,
        "pageNumber": 0,
        "paged": true,
        "unpaged": false
    },
    "totalElements": 10,
    "last": false,
    "totalPages": 2,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 5,
    "first": true,
    "empty": false
}
```
## Add new counterparty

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