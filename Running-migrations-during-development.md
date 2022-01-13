When you change any models migrations must also be created and implemented. That’s easily done by issuing two commands (containers must be running of course):

```
$ docker exec -it lopokulu_app_1 python3 src/manage.py makemigrations
$ docker exec -it lopokulu_app_1 python3 src/manage.py migrate
```

In addition to being faster than restarting containers there is no need to restart containers at all actually.