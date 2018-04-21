# Explore India, API' Doc

### Domain

> Explore India: https://ei.wevands.com

* ## API's Response pattern

### Success
Success indicated by `"success": true`, followed by `"message": "..."`, `"response": [{..},{..}]`.

**Example:**
```
{
    "success": true,
    "message": "...",
    "response": [
        {
            ...
        },
        {
            ...
        }
    ]
}
```

### Error
Error's indicated by `"success": false`, followed by `"message": "..."`.

**Example:**
```
{
    "success": false,
    "message": "Invalide Token or Request"
}
```

* ## Constants 
### Status
Indicated by `"..._status": 1 or 2` wherein `1 = false` and `2 = true`.

**Example:**
```
user_status = 1 //  that is user_status = inactive
user_status = 2 //  that is user_status = active

city_status = 1 // that is city_status = unverified
city_status = 2 // that is city_status = verified

place_status = 1 // that is place_status = unverified
place_status = 2 // that is place_status = verified

...
```
### token (for development)
> Token for development purpose is available in Slack channel #cp_eplore_india, or contact Mod's/Co. Mod's.

* ## API's

### State's (All states in India)
 Url: https://ei.wevands.com/api/v1.0.0/states.php (Right click and click on "Copy link ..")
 
 #### PARAMS
   | **param** | **value type** |
   |-----------|----------------|
   | `token`   | unique token   |

 #### Response Example:
 ```
 {
    "success": true,
    "message": "Success",
    "response": [
        {
            "state_id": "1",
            "state_name": "Andhra Pradesh",
            "state_status": "2",
            "state_code": "AP"
        },
        {
            "state_id": "2",
            "state_name": "Arunachal Pradesh",
            "state_status": "2",
            "state_code": "AR"
        },
        {
            ...
        },
        ...
    ]
 }
```

### Cities (All `cities` in particular `state`)
 Url: https://ei.wevands.com/api/v1.0.0/cities.php (Right click and click on "Copy link ..")
 
 #### PARAMS
   | **param**    | **value type** |
   |--------------|----------------|
   | `token`      | unique token   |
   | `state_code` | State Code     |

 #### Response Example:
 ```
 {
    "success": true,
    "message": "Success",
    "response": [
        {
            "city_id": "14",
            "city_name": "Nagpur",
            "city_status": "1",
            "user_id": "12",
            "add_date": "2018-03-26 22:03:17"
        },
        {
            "city_id": "42",
            "city_name": "Nasik",
            "city_status": "1",
            "user_id": "43",
            "add_date": "2018-04-05 14:44:16"
        },
        {
            ...
        },
        ...
    ]
 }
```
