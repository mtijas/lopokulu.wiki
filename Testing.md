## Running tests locally within docker container

Unit tests should be run after any changes made to the code base. Tests can be easily run in the command line with:

`$ docker exec -t lopokulu_app_1 python3 src/manage.py test src`

Django/Python will then output the results directly to your terminal:

```
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
................
----------------------------------------------------------------------
Ran 16 tests in 2.082s

OK
Destroying test database for alias 'default'...
```

## Automated testing in Jenkins

Tests are also run after each commit to the repository. Please still consider running tests locally and committing only passing code to the repository.

Results of automated testing are available at [TBD](#).