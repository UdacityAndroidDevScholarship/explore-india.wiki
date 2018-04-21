# Explore India, API' Doc

### Domain

> Explore India: https://ei.wevands.com

## API's Response pattern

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

## API's

### State (All states in India)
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
