# API

## Serverlist

* **GET /api/server/** 

Description: Get all servers as a paginated list

Response:
```json
{
   "total":38,
   "per_page":15,
   "current_page":1,
   "last_page":3,
   "next_page_url":"http://minecraft-datbase.com/api?page=2",
   "prev_page_url":null,
   "from":1,
   "to":15,
   "data":[
      {
         "id":1,
         "address":"example.minecraft.com",
         "motd":"§6■ ■ ■ §4§lE§a§lxample",
         "version":"Spigot 1.9",
         "online":0,
         "onlinemode":1,
         "players":0,
         "maxplayers":1024,
         "ping":null,
         "created_at":"2016-04-12 14:18:44",
         "updated_at":"2016-04-13 11:08:11",
         "deleted_at":null
      },
[...]
```

* **GET /api/server?page=pageNumber**

Description: Lists the servers from a specific page

Example: /api/server?page=2

Response: Similar to the one above


* **GET /api/server/{address}**

Description: Get specific server info

Example: /api/server/example.minecraft.com

Response:
```json
{  
   "id":3,
   "address":"example.minecraft.com",
   "motd":"§6■ ■ ■ §4§lE§a§lxample",
   "version":"BungeeCord 1.8",
   "online":1,
   "onlinemode":null,
   "players":20052,
   "maxplayers":20000,
   "ping":9,
   "created_at":"2016-04-12 14:19:07",
   "updated_at":"2016-04-16 17:10:00",
   "deleted_at":null
}
```

* **GET /api/server/{address}/favicon**

Description: Get the favicon of the server

Example: /api/server/example.minecraft.com/favicon

Response: PNG image


### Banner generator

Not implemented

***

## Players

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

### UUID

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

***

## Plugins


***

## Statistics
#### GET /api/stats

Description: Get some basic stats about this project

Response:
```json
{  
   "totalServers":4906,
   "onlineServers":4402,
   "serverPlayers":"73298",
   "totalServerPlayers":"2501466",
   "onlineModeServer":2142,
   "offlineModeServer":202,
   "unkownModeServer":2058,
   "avgPing":"221.6461",
   "players":18107,
   "skins":1
}
[...]
```

***

ToDo: 
* Java Example
* PHP Example