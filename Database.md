create database.json in directory /App/config/
structure like this

```
{
	"dev" : {
		"driver" : "mongodb",
		"mongodb" : {
			"connection" : {
				"host" : "localhost",
				"port" : 27017,
				"db" : "duku"
			}
		}
	},
	"production" : {
		"driver" : "mongodb",
		"mongodb" : {
			"connection" : {
				"host" : "localhost",
				"port" : 27017,
				"db" : "duku"
			}
		}
	}
}
```