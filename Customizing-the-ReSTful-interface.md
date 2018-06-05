### HTTP methods

To explicitly specify which methods should be allowed for the endpoint, pass a list as the value of keyword argument methods:

```
manager.create_api(Person, methods=['GET', 'POST', 'DELETE'])
```

### API prefix

To create an API at a different prefix, use the url_prefix keyword argument:
```
manager.create_api(Person, url_prefix='/api/v2')
```
Then your API for Person will be available at /api/v2/person.

### Collection name

By default, the name of the collection which appears in the URLs of the API will be the name of the table that backs your model. If your model is a SQLAlchemy model, this will be the value of its __tablename__ attribute. If your model is a Gatco-SQLAlchemy model, this will be the lowercase name of the model with camel case changed to all-lowercase with underscore separators. For example, a class named MyModel implies a collection name of 'my_model'. Furthermore, the URL at which this collection is accessible by default is /api/my_model.

To provide a different name for the model, provide a string to the collection_name keyword argument of the APIManager.create_api() method:

```
apimanager.create_api(Person, collection_name='people')
```

Then the API will be exposed at /api/people instead of /api/person.

### Specifying one of many primary keys

If your model has more than one primary key (one called id and one called username, for example), you should specify the one to use:

```
manager.create_api(User, primary_key='username')
```
If you do this, Gatco-RestAPI will create URLs like /api/user/myusername instead of /api/user/137.