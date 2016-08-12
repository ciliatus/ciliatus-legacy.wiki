# REST API

Base URL: /api/v1
The API will always return an HTTP status code alongside a JSON body.

## JSON

The base JSON the API returns consists of `data` or `error` and `meta`:

```
{
    data: {},
    error: {},
    meta: {}
}
```

#### data

The data field can contain a single model, or a paginated list of models. In the later case you will also find pagination information in the meta section. See the components' wiki pages for detailed information.

Usually, data contains more details when requesting an explicit model (show) instead of indexing.

#### meta

* redirect contains redirect information for the ciliatus frontend
```
redirect: {
    url: '',
    delay: ''
}
```

* pagination contains information about the current page, number of pages, number of items and items per page
```
pagination: {
    total_items: '',
    total_pages: '',
    current_page: '',
    per_page: ''
}
```

* error contains information in case the request was not successful. `error_code` is a model specific code - do not confuse this with HTTP codes.

```
error: {
    error_code: '',
    message: ''
}    
```

## URL

This explains the basic structure of the API URLs. For more details regarding REST APIs, please refer to the laravel documentation: [https://laravel.com/docs/5.1/controllers#restful-resource-controllers](https://laravel.com/docs/5.1/controllers#restful-resource-controllers).

For this example we will be using the `Animal` model.

**Index**
* URL: /animals
* Method: GET
* Parameters: _none_
* Returns: Paginated list of animals
* Requires ability: grant_api-list

**Show**
* URL: /animals/$id
* Method: GET
* Parameters:
  * _(UUID)_ id - Animal ID
* Returns: Transformed animal object
* Requires ability: grant_api-read

**Create**
* URL: /animals
* Method: POST
* Parameters: _Depending on the model, normally (String)_ name
* Returns: Success/Error details and id of the new model
* Requires ability: grant_api-write:animal

**Delete**
* URL: /animals/$id/delete
* Method: DELETE
* Parameters:
  * _(UUID)_ id - Animal ID
* Returns: Success/Error details
* Requires ability: grant_api-write:animal

**Update**
* URL /animals/$id
* Method: PUT/PATCH
* Parameters:
  * _(UUID)_ id - Animal ID
* Returns: Success/Error details
* Requires ability: grant_api-write:animal


### Error Codes

* 200 - OK
* 401 - Unauthorized
* 404 - Model not found
* 422 - Unprocessable Entity (in case of missing parameters, etc)
* 500 - Server Error