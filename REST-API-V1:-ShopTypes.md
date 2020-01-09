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

List all shoptypes. You can use the filter query parameter to fetch issues:

`GET /api/shoptypes`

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
            "id": 4,
            "name": "Ларек",
            "manufacturer": {
                "version": 0,
                "id": 2,
                "name": "ООО Производитель2",
                "active": true
            },
            "active": true
        },
        {
            "version": 0,
            "id": 3,
            "name": "Магазин",
            "manufacturer": {
                "version": 0,
                "id": 1,
                "name": "ООО Производитель1",
                "active": true
            },
            "active": true
        },
        {
            "version": 0,
            "id": 2,
            "name": "Маркет",
            "manufacturer": {
                "version": 0,
                "id": 1,
                "name": "ООО Производитель1",
                "active": true
            },
            "active": true
        },
        {
            "version": 0,
            "id": 5,
            "name": "Прилавок",
            "manufacturer": {
                "version": 0,
                "id": 2,
                "name": "ООО Производитель2",
                "active": true
            },
            "active": true
        },
        {
            "version": 0,
            "id": 1,
            "name": "Супермаркет",
            "manufacturer": {
                "version": 0,
                "id": 1,
                "name": "ООО Производитель1",
                "active": true
            },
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
        "pageSize": 2000,
        "pageNumber": 0,
        "paged": true,
        "unpaged": false
    },
    "totalElements": 5,
    "last": true,
    "totalPages": 1,
    "size": 2000,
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