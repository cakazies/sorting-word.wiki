
## Sorting word
This endpoint for sorting about paragraf or word

### Endpoint Sorting Word

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Sorting|POST|`/api/sorting`| this endpoint for sorting

### Authorization
this endpoint no auth

### Request 
this request using form data

|Key	|Value		|
|-----------|-----------|
|paragraf|let says this is example |

### Response 

#### Code 400
````javascript
{
    "message": "failed",
    "success": false,
    "data": "please set your input paragraf"
}
```` 

#### Code 200 
````javascript
{
    "message": "ok",
    "success": false,
    "data": [
        {
            "Key": "word",
            "Value": 2
        },
        {
            "Key": "example",
            "Value": 2
        },
        {
            "Key": "this",
            "Value": 1
        },
        {
            "Key": "is",
            "Value": 1
        }
    ]
}
````
