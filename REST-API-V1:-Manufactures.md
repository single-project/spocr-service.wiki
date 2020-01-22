### Manufactures

## Get a single manufacturer

**Request**

`GET /api/manufactures/:manufacturer_id`

**Response**

```json
{
    "version": 0,
    "id": 1,
    "name": "Производитель 1",
    "active": true
}
```

## List of manufactures

List all manufactures. You can use the filter query parameter to fetch issues:

`GET /api/manufactures`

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
            "name": "Производитель 1",
            "active": true
        },
        {
            "version": 0,
            "id": 2,
            "name": "Производитель 2",
            "active": true
        }
    ],
    "numberOfElements": 2,
    "page": 0,
    "size": 50,
    "sort": "name: ASC",
    "totalElements": 2,
    "totalPages": 1
}
```

## Add new manufacturer

`POST /api/manufactures`

**Request**

```json
{
  "active": true,
  "name": "Имя производителя"
}
```

## Edit an manufacturer

`PATCH /api/manufactures/:manufacturer_id`

**Request**

```json
{
  "name": "Новое Имя",
  "active": false,
  "version": 1,

}
```