
## Sorting word
This endpoint for sorting about paragraf or word

### Endpoint Sorting Word

|Command	|Method		|Routes		|Description	|
|-----------|-----------|-----------|---------------|
|Sorting|POST|`/api/sorting`| this endpoint for sorting

### cURL 
````
curl --location --request POST 'localhost:8080/api/sorting' \
--form 'paragraf="&8You can use the Duplicate ()&%^&property to pick up the settings of all the properties of a duplicated ParagraphFormat object.
	"'
````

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
