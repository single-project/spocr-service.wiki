# Shops

## Get a single shop

**Request**

`GET /api/shops/:shop_id`

**Response**

```json
{
            "version": 0,
            "id": 6,
            "name": "яTSM Ростов",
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
                        "name": "ООО Нестле",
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
            "name": "s1",
            "counterparty": {
                "version": 0,
                "id": 1,
                "name": "Оптовый склад табак",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 10,
            "name": "s10",
            "counterparty": {
                "version": 0,
                "id": 10,
                "name": "яАг Нестле Ростов 01 Жидков (уволен)",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 2,
            "name": "s2",
            "counterparty": {
                "version": 0,
                "id": 2,
                "name": "Латариа",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 3,
            "name": "s3",
            "counterparty": {
                "version": 0,
                "id": 3,
                "name": "Пересортица",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 4,
            "name": "s4",
            "counterparty": {
                "version": 0,
                "id": 4,
                "name": "Недостача на складе (после ревизии)",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 5,
            "name": "s5",
            "counterparty": {
                "version": 0,
                "id": 5,
                "name": "Списание СКЛАДСКОЕ",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 6,
            "name": "яTSM Ростов",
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
                        "name": "ООО Нестле",
                        "active": true
                    },
                    "active": true
                }
            ],
            "active": true
        },
        {
            "version": 0,
            "id": 7,
            "name": "s7",
            "counterparty": {
                "version": 0,
                "id": 7,
                "name": "Начальный остаток",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 8,
            "name": "s8",
            "counterparty": {
                "version": 0,
                "id": 8,
                "name": "Веста Фудс  ООО (пост-к)",
                "active": true
            },
            "shopTypes": [],
            "active": true
        },
        {
            "version": 0,
            "id": 9,
            "name": "s9",
            "counterparty": {
                "version": 0,
                "id": 9,
                "name": "яФилиалы",
                "active": true
            },
            "shopTypes": [],
            "active": true
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 2000,
        "offset": 0,
        "unpaged": false,
        "paged": true
    },
    "totalElements": 10,
    "totalPages": 1,
    "last": true,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 10,
    "first": true,
    "size": 2000,
    "number": 0,
    "empty": false
}
```

## Add new Shop

`POST /api/shops`

**Request**

```json
{
  "active": true,
  "name": "shop1",
  "counterparty": {"id":1}
}
```

## Edit an Shop

**Common**

`PATCH /api/shops/:shop_id`

**Request**

```json
{
  "name": "New name",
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