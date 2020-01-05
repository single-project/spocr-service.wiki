### Manufactures

## Get a single manufacturer

**Request**

`GET /api/manufactures/:manufacturer_id`

**Response**

```json
{
    "version": 0,
    "id": 1,
    "name": "m1",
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
            "name": "m1",
            "active": true
        },
        {
            "version": 0,
            "id": 2,
            "name": "m2",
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
    "totalElements": 2,
    "totalPages": 1,
    "last": true,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 2,
    "first": true,
    "size": 2000,
    "number": 0,
    "empty": false
}
```

## Add new manufacturer

`POST /api/manufactures`

**Request**

```json
{
  "active": true,
  "name": "manufacturer2"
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