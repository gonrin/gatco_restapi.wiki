**POST**
```
def post_preprocess(request, data=None, Model=None, **kw):
    """Accepts 'data' argument which is the dictionary of fields to set on the new instance of the model.
    Accepts 'Model' argument which is the model class.
    """
    pass

def post_postprocess(request, result=None, Model=None, headers={}, **kw):
    """Accepts 'result' argument which is the dictionary of fields to set on the new instance of the model.
    Accepts 'Model' argument which is the model class.
    """
    pass
```