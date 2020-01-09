# Shops

## Get a single shop

**Request**

`GET /api/shops/:shop_id`

**Response**

```json
{
            "version": 0,
            "id": 1,
            "name": "Магазин1",
            "counterparty": {
                "version": 0,
                "id": 2,
                "name": "Контагент2",
                "active": true
            },
            "shopTypes": [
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
            "active": true
        }
```

## List of shops

List all shops. You can use the filter query parameter to fetch issues:

`GET /api/shops`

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
            "name": "Магазин1",
            "counterparty": {
                "version": 0,
                "id": 2,
                "name": "Контагент2",
                "active": true
            },
            "shopTypes": [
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
            "active": true
        },
        {
            "version": 0,
            "id": 2,
            "name": "Магазин2",
            "counterparty": {
                "version": 0,
                "id": 7,
                "name": "Контагент7",
                "active": true
            },
            "shopTypes": [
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
            "active": true
        },
        {
            "version": 0,
            "id": 3,
            "name": "Магазин3",
            "counterparty": {
                "version": 0,
                "id": 2,
                "name": "Контагент2",
                "active": true
            },
            "shopTypes": [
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
                }
            ],
            "active": true
        },
        {
            "version": 0,
            "id": 4,
            "name": "Магазин4",
            "counterparty": {
                "version": 0,
                "id": 6,
                "name": "Контагент6",
                "active": true
            },
            "shopTypes": [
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
                }
            ],
            "active": true
        },
        {
            "version": 0,
            "id": 5,
            "name": "Магазин5",
            "counterparty": {
                "version": 0,
                "id": 4,
                "name": "Контагент4",
                "active": true
            },
            "shopTypes": [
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
                }
            ],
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
    "totalElements": 1000,
    "last": false,
    "totalPages": 200,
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

## Add new Shop

`POST /api/shops`

**Request**

```json
{
  "active": true,
  "name": "Магазин 99",
  "counterparty": {"id":1}
}
```

## Edit an Shop

**Common**

`PATCH /api/shops/:shop_id`

**Request**

```json
{
  "name": "Новое Имя",
  "active": false,
  "counterparty": {"id":2}
  "version": 1,

}
```

**Put ShopType to Shop**

`PUT /api/shops/:shop_id`

```json
{
  "id": 1
}
```