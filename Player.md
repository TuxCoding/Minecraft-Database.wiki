## Playerlist

* **GET /api/player/** 

Description: Get all players as a paginated list

Response:
```json
{
   "total":13,
   "per_page":15,
   "current_page":1,
   "last_page":1,
   "next_page_url":null,
   "prev_page_url":null,
   "from":1,
   "to":13,
   "data":[
      {
          "id":1,
          "uuid":"069a79f4-44e9-4726-a5be-fca90e38aaf5",
          "name":"Notch",
          "created_at":"2016-05-09 15:04:00",
          "updated_at":"2016-05-09 15:04:00"
       },
[...]
```


* **GET /api/player?page=pageNumber**

Description: Lists the players from a specific page

Example: /api/player?page=2

Response: Similar to the one above


* **GET /api/player/{name}**

Description: Get specific player info

Example: /api/player/notch

Response:
```json
[
   {
      "id":1,
      "uuid":"069a79f4-44e9-4726-a5be-fca90e38aaf5",
      "name":"Notch",
      "created_at":"2016-05-09 15:04:00",
      "updated_at":"2016-05-09 15:04:00"
   }
]
```

## UUID

* **GET /api/player/{uuid}**

Description: Get specific player info

Example: /api/player/069a79f4-44e9-4726-a5be-fca90e38aaf5

Response:
```json
[
   {
      "id":1,
      "uuid":"069a79f4-44e9-4726-a5be-fca90e38aaf5",
      "name":"Notch",
      "created_at":"2016-05-09 15:04:00",
      "updated_at":"2016-05-09 15:04:00"
   }
]
```

***

## Skins