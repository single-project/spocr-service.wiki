# ShopTypes

## Get a single shoptype

**Request**

`GET /api/shoptypes/:shop_type_id`

**Response**

```json
{
    "version": 0,
    "id": 1,
    "name": "Супермаркет",
    "manufacturer": {
        "version": 0,
        "id": 1,
        "name": "ООО Производитель 1",
        "active": true
    },
    "active": true
}
```

## List of shoptypes

List all shoptypes. You can use the filter query parameter to fetch shoptypes:

`GET /api/shoptypes`

**Parameters**

| Param  | Description  | Example |
|---|---|---|
| `q` | Search by part of name.  | ?q=partofname|
| `active ` |  Sign that entity is active. Available values are `true/false`. | ?active=true |
| `page` | Page number | ?page=1 |
| `size` |  Page rows limit | ?size=100 |
| `sort` |  Sorting. Available values for the direction are `asc/desc`. | ?sort=id,asc |

**Response**

```json
{
    "content": [
        {
            "id": 4,
            "name": "Ларек",
            "version": 0,
            "active": true,
            "manufacturer": {
                "id": 2,
                "name": "ООО Производитель2",
                "version": 0,
                "active": true
            }
        },
        {
            "id": 3,
            "name": "Магазин",
            "version": 0,
            "active": true,
            "manufacturer": {
                "id": 1,
                "name": "ООО Производитель1",
                "version": 0,
                "active": true
            }
        },
        {
            "id": 2,
            "name": "Маркет",
            "version": 0,
            "active": true,
            "manufacturer": {
                "id": 1,
                "name": "ООО Производитель1",
                "version": 0,
                "active": true
            }
        },
        {
            "id": 5,
            "name": "Прилавок",
            "version": 0,
            "active": true,
            "manufacturer": {
                "id": 2,
                "name": "ООО Производитель2",
                "version": 0,
                "active": true
            }
        },
        {
            "id": 1,
            "name": "Супермаркет",
            "version": 0,
            "active": true,
            "manufacturer": {
                "id": 1,
                "name": "ООО Производитель1",
                "version": 0,
                "active": true
            }
        }
    ],
    "totalPages": 1,
    "totalElements": 5,
    "numberOfElements": 5,
    "size": 5,
    "page": 0,
    "sort": "name: ASC"
}
```

## Add new shoptype

`POST /api/shoptypes`

**Request**

```json
{
  "active": true,
  "name": "Новое Имя",
  "manufacturer":{"id":2}
}
```

## Edit an shoptype

**Common**

`PATCH /api/shoptypes/:shop_type_id`

**Request**

```json
{
  "active": false,
  "manufacturer": {"id":3},
  "version": 0,
}
```

**Put shoptype to shop**

`PUT /api/shops/:shop_id`

```json
{
  "id": 1
}
```