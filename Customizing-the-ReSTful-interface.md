### Specifying one of many primary keys

If your model has more than one primary key (one called id and one called username, for example), you should specify the one to use:

```
manager.create_api(User, primary_key='username')
```
If you do this, Gatco-RestAPI will create URLs like /api/user/myusername instead of /api/user/137.