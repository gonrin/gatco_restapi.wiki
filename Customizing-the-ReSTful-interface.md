## HTTP methods

To explicitly specify which methods should be allowed for the endpoint, pass a list as the value of keyword argument methods:

```
manager.create_api(Person, methods=['GET', 'POST', 'DELETE'])
```

## API prefix

To create an API at a different prefix, use the url_prefix keyword argument:
```
manager.create_api(Person, url_prefix='/api/v2')
```
Then your API for Person will be available at /api/v2/person.

## Collection name

By default, the name of the collection which appears in the URLs of the API will be the name of the table that backs your model. If your model is a SQLAlchemy model, this will be the value of its __tablename__ attribute. If your model is a Gatco-SQLAlchemy model, this will be the lowercase name of the model with camel case changed to all-lowercase with underscore separators. For example, a class named MyModel implies a collection name of 'my_model'. Furthermore, the URL at which this collection is accessible by default is /api/my_model.

To provide a different name for the model, provide a string to the collection_name keyword argument of the APIManager.create_api() method:

```
apimanager.create_api(Person, collection_name='people')
```

Then the API will be exposed at /api/people instead of /api/person.

## Specifying one of many primary keys

If your model has more than one primary key (one called id and one called username, for example), you should specify the one to use:

```
manager.create_api(User, primary_key='username')
```
or

```
manager.create_api(User,
                      methods=['GET', 'POST', 'DELETE', 'PUT'],
                      url_prefix='/api/v1',
                      collection_name='user',
                      primary_key='username'
                      )
```

If you do this, Gatco-RestAPI will create URLs like /api/user/myusername instead of /api/user/137.

## Specifying which columns are provided in responses

By default, all columns of your model will be exposed by the API. If the include_columns keyword argument is an iterable of strings, only columns with those names (that is, the strings represent the names of attributes of the model which are Column objects) will be provided in JSON responses for GET requests.

For example, if your models are defined like this

```
class Person(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.Unicode, unique=True)
    birth_date = db.Column(db.Date)
    computers = db.relationship('Computer')
```

and you want your JSON responses to include only the values of the name and birth_date columns, create your API with the following arguments:
```
apimanager.create_api(Person, include_columns=['name', 'birth_date'])
```

Now requests like GET /api/person/1 will return JSON objects which look like this:
```
{"name": "Jeffrey", "birth_date": "1999-12-31"}
```

The exclude_columns keyword argument works similarly; it forces your JSON responses to include only the columns not specified in exclude_columns. For example:

```
apimanager.create_api(Person, exclude_columns=['name', 'birth_date'])
```

will produce responses like:

```
{"id": 1, "computers": [{"id": 1, "vendor": "Apple", "model": "MacBook"}]}
```

In this example, the Person model has a one-to-many relationship with the Computer model. To specify which columns on the related models will be included or excluded, include a string of the form '<relation>.<column>', where <relation> is the name of the relationship attribute of the model and <column> is the name of the column on the related model which you want to be included or excluded. For example:

```
includes = ['name', 'birth_date', 'computers', 'computers.vendor']
apimanager.create_api(Person, include_columns=includes)
```

will produce responses like:

```
{
  "name": "Jeffrey",
  "birth_date": "1999-12-31",
  "computers": [{"vendor": "Apple"}]
}
```