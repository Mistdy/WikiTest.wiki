
# GET : {apiKey}/articles 


### *Description:* 
Asynchronously retrieves article resources that match the specified criteria. 


* * *

### *Parameters:*


- ***apiKey*** - A value that uniquely identifies user&#39;s application on the system. 

```
 {
    "type": "string",
    "required": true
 } 

```

- ***embed*** - Comma separated list of resources to be contained within the current representation. 

```
 {
    "type": "string",
    "required": false
 } 

```

- ***sort*** - A string used to set the article property to sort the result collection by. 

```
 {
    "type": "string",
    "required": false
 } 

```

- ***rpp*** - A value used to limit the size of result set per page. 

```
 {
    "type": "integer",
    "required": false
 } 

```

- ***page*** - A value used to se the page size, i.e. to retrieve certain article subset from the storage. 

```
 {
    "type": "integer",
    "required": false
 } 

```

- ***tags*** - A value used to restrict the search to article resources with these tags. Multiple tags should be comma separated. 

```
 {
    "type": "string",
    "required": false
 } 

```

- ***statuses*** - Comma separated list of article statuses that specify where search should be done (Allowed statuses:
             Published, Draft and Archived). 

```
 {
    "type": "string",
    "required": false
 } 

```

- ***endDate*** - A value used to specify the article creation date until (and including) which article resource collection
             should be returned. 

```
 {
    "type": "ISO 8601 Format",
    "required": false
 } 

```

- ***startDate*** - A value used to specify the article creation date starting from which article resource collection should be returned. 

```
 {
    "type": "ISO 8601 Format",
    "required": false
 } 

```

- ***searchQuery*** - A string referencing article rating properties using the phrase or query search. 

```
 {
    "type": "string",
    "required": false
 } 

```


* * *

### *Response Codes:*


- ***400  Bad Request*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Requested action could not be understood by the system. 


- ***200  OK*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Article subset is successfully retrieved from the system. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <p> ***Please check the [Available Embeds](#available-embeds) documentation part for more details on the available embeds!*** </p>

```
 {
    "statistics": {
      "type": "object",
      "required": false
    },
    "embed": {
      "values": [
        "Statistics"
      ]
    },
    "item": {
      "type": "array",
      "required": false,
      "items": {
        "allowComments": {
          "type": "boolean",
          "required": false
        },
        "archiveDate": {
          "type": "ISO 8601 Format",
          "required": false
        },
        "author": {
          "type": "object",
          "required": false
        },
        "authorId": {
          "type": "UUID",
          "required": false
        },
        "comments": {
          "type": "array",
          "required": false,
          "items": {
            "type": "object"
          }
        },
        "content": {
          "type": "string",
          "required": false
        },
        "publishDate": {
          "type": "ISO 8601 Format",
          "required": false
        },
        "ratings": {
          "type": "array",
          "required": false,
          "items": {
            "type": "object"
          }
        },
        "slug": {
          "type": "string",
          "required": false
        },
        "status": {
          "type": "integer",
          "required": false
        },
        "tags": {
          "type": "array",
          "required": false,
          "items": {
            "type": "object"
          }
        },
        "title": {
          "type": "string",
          "required": false
        },
        "dateCreated": {
          "type": "ISO 8601 Format",
          "required": false
        },
        "dateUpdated": {
          "type": "ISO 8601 Format",
          "required": false
        },
        "id": {
          "type": "UUID",
          "required": false
        },
        "embed": {
          "values": [
            "Author"
          ]
        }
      }
    },
    "page": {
      "type": "integer",
      "required": false
    },
    "recordsPerPage": {
      "type": "integer",
      "required": false
    },
    "searchQuery": {
      "type": "string",
      "required": false
    },
    "sort": {
      "type": "string",
      "required": false
    },
    "totalRecords": {
      "type": "integer",
      "required": false
    }
 } 

```

- ***204  No Content*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Requested action has been successfully processed, but the response is intentionally blank. 


- ***401  Unauthorized*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Requested action requires authentication. 


- ***403  Forbidden*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; System refuses to fulfill the requested action. 


- ***404  Not Found*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Specified article resource does not exist in the system. 


- ***500  Internal Server Error*** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A generic error has occurred on the system. 






* * *

### *Available Embeds:*





#### *Statistics*

```
 {
    "archiveCount": {
      "type": "integer",
      "required": false
    },
    "draftCount": {
      "type": "integer",
      "required": false
    },
    "publishedCount": {
      "type": "integer",
      "required": false
    },
    "tagStats": {
      "type": "array",
      "required": false,
      "items": {
        "type": "object"
      }
    },
    "dateCreated": {
      "type": "ISO 8601 Format",
      "required": false
    },
    "dateUpdated": {
      "type": "ISO 8601 Format",
      "required": false
    },
    "id": {
      "type": "UUID",
      "required": false
    },
    "embed": {
      "type": "array",
      "required": false,
      "items": {
        "type": "string"
      }
    }
 } 

```

#### *Author*

```
 {
    "displayName": {
      "type": "string",
      "required": false
    },
    "id": {
      "type": "UUID",
      "required": true
    },
    "dateCreated": {
      "type": "ISO 8601 Format",
      "required": false
    },
    "dateUpdated": {
      "type": "ISO 8601 Format",
      "required": false
    },
    "embed": {
      "type": "array",
      "required": false,
      "items": {
        "type": "string"
      }
    }
 } 

```






* * *

### *Notes:* 
- Each object contains ***Links*** array property where each item in the array is a link description object which describes the link relations of the instances. The link relations are described by the ***href*** and ***templated*** properties. For more details on the HAL conventions see: [Hypertext Application Language] (http://stateless.co/hal_specification.html).

-  Search Types: Query string can be specified using the SQL like query language which searches through
   available article resources by using the basic SQL syntax. In contrast to the query string, phrase string
   should contain keyword or exact sentence. Only articles that contain phrase string in at least one of the
   search fields will be listed. Search fields are: article author and article name.
  
   Search Requirements: Search is case-sensitive. 

