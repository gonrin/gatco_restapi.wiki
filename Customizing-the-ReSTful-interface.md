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

### Specifying one of many primary keys

If your model has more than one primary key (one called id and one called username, for example), you should specify the one to use:

```
manager.create_api(User, primary_key='username')
```
If you do this, Gatco-RestAPI will create URLs like /api/user/myusername instead of /api/user/137.