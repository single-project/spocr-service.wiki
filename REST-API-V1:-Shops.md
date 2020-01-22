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
            "id": 1,
            "name": "Магазин1",
            "version": 0,
            "active": true,
            "counterparty": {
                "id": 8,
                "name": "Контагент8",
                "version": 0,
                "active": true
            },
            "shopTypes": [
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
                }
            ]
        },
        {
            "id": 10,
            "name": "Магазин10",
            "version": 0,
            "active": true,
            "counterparty": {
                "id": 4,
                "name": "Контагент4",
                "version": 0,
                "active": true
            },
            "shopTypes": [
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
                }
            ]
        }
    ],
    "totalPages": 500,
    "totalElements": 2,
    "numberOfElements": 2,
    "size": 2,
    "page": 0,
    "sort": "name: ASC"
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