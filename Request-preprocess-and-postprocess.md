To apply a function to the request parameters and/or body before the request is processed, use the preprocess keyword argument. To apply a function to the response data after the request is processed (immediately before the response is sent), use the postprocess keyword argument. Both preprocess and postprocess must be a dictionary which maps HTTP method names as strings (with exceptions as described below) to a list of functions. The specified functions will be applied in the order given in the list.

Since GET and PATCH (and PUT) requests can be made not only on individual instances of the model but also the entire collection of instances, you must separately specify which functions to apply in the individual case and which to apply in the collection case. For example:

```
# Define pre- and postprocessor functions as described below.
def pre_get_single(**kw): pass
def pre_get_many(**kw): pass
def post_patch_many(**kw): pass
def pre_delete(**kw): pass

# Create an API for the Person model.
manager.create_api(Person,
                   # Allow GET, PATCH, and POST requests.
                   methods=['GET', 'PATCH', 'DELETE'],
                   # Allow PATCH requests modifying the whole collection.
                   allow_patch_many=True,
                   # A list of preprocessors for each method.
                   preprocess={
                       'GET_SINGLE': [pre_get_single],
                       'GET_MANY': [pre_get_many],
                       'DELETE': [pre_delete]
                       },
                   # A list of postprocessors for each method.
                   postprocess={
                       'PATCH_MANY': [post_patch_many]
                       }
                   )
```

As introduced in the above example, the dictionary keys for the preprocess and postprocess can be one of the following strings:

- 'POST' for requests to post a new instance of the model.
- 'GET_SINGLE' for requests to get a single instance of the model.
- 'GET_MANY' for requests to get multiple instances of the model.
- 'PATCH_SINGLE' or 'PUT_SINGLE' for requests to patch a single instance of the model.
- 'PATCH_MANY' or 'PUT_MANY' for requests to patch multiple instances of the model.
- 'DELETE_SINGLE' for requests to delete an instance of the model.
- 'DELETE_MANY' for requests to delete multiple instances of the model.

**GET**
```
def get_single_preprocess(request=None, instance_id=None, Model=None, **kw):
    """Accepts a single argument, `instance_id`, the primary key of the
    instance of the model to get.

    """
    pass

def get_single_postprocess(request=None, result=None, Model=None, headers={}, **kw):
    """Accepts 'result' argument which is the dictionary of fields to set on the new instance of the model.
    'Model' argument which is the model class.
    'headers' dictionary which is set to the response
    """
    pass
```
and for the collection:
```
def get_many_preprocessor(request=None, search_params=None, Model=None, **kw):
    """Accepts argument, `search_params`, which is a dictionary containing the search parameters for the request.
    """
    pass

def get_many_postprocessor(request=None, result=None, search_params=None, Model=None, headers=headers, **kw):
    """Accepts argument `result` which is the dictionary
    representation of the JSON response which will be returned to the
    client
    `search_params` which is a dictionary containing the search parameters for the request.
    """
    pass
```


**POST**
```
def post_preprocess(request=None, data=None, Model=None, **kw):
    """Accepts 'data' argument which is the dictionary of fields to set on the new instance of the model.
    Accepts 'Model' argument which is the model class.
    """
    pass

def post_postprocess(request=None, result=None, Model=None, headers={}, **kw):
    """Accepts 'result' argument which is the dictionary of fields to set on the new instance of the model.
    Accepts 'Model' argument which is the model class.
    """
    pass
```