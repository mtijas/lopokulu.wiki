## Install the prerequisites

##### Linux (package names on Debian/Ubuntu):

*   `docker.io`
    
*   `docker-compose`
    
*   `git`
    
*   `openssh-client`
    
*   a text editor
    

##### Windows

The same packages as above on WSL2, or:

*   Docker Desktop
    
*   Git
    
*   a text editor
    

## Add SSH keys to your GitHub account

[https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

[https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## (Linux/WSL2 only) Gain the superpower to docker yourself without typing `sudo` every time

1.  `$ sudo usermod -aG docker your-username`
    
2.  Relogin, or open a new WSL2 session
    

## Get a local copy of the project repository

1.  `cd` into the directory you want to place the git repository clone
    
2.  `$ git clone git@github.com:mtijas/lopokulu.git`
    

## Set environment variables for the containers

Save the following in `lopokulu/.env` (create a new text file called `.env`):

```
DEBUG=True
ADMINER_DEFAULT_SERVER=postgres
POSTGRES_USER=lopokulu
POSTGRES_DB=lopokulu
POSTGRES_PASSWORD=lopokulu
POSTGRES_PORT=5432
POSTGRES_HOST=postgres
PGDATA=/var/lib/postgresql/data/pgdata
SECRET_KEY='django-insecure-!0#jh@%9*oz=b1^&!3khm6-5g)x2o2g89xr#i5-f0!jns&xbma'
ALLOWED_HOSTS=localhost,127.0.0.1
AXES_ENABLED=False
AXES_PROXY_COUNT=None
AXES_PROXY_PREFER_X_FORWARDED_FOR=False
AXES_COOLOFF_TIME=0.25
```

Setting `AXES_PROXY_PREFER_X_FORWARDED_FOR` to `True` makes Axes fetch the client IP
address from the `X-Forwarded-For` HTTP header. 

_Please note that these values are not safe for production!_

## Launch the containers

1.  `$ cd lopokulu`
    
2.  `$ docker-compose up --build`
    

## Login into the adminer and import the sqldump

1.  Open `http://localhost:8081` in web browser
    
2.  Login:
    
    *   Järjestelmä: PostgreSQL
        
    *   Palvelin: postgres
        
    *   Käyttäjänimi: lopokulu
        
    *   Salasana: lopokulu
        
    *   Tietokanta: lopokulu
        
3.  Open Tuonti
    
4.  Click browse, and select the `lopokulu/sql/local-dev-data.sql`

5.  Click Suorita
    

Your environment should be ready for development!

App: `http://localhost:8080`

App admin ui: `http://localhost:8080/admin`

Default admin account credentials:

*   Email address: lopokulu@foo.bar
    
*   Password: lopokulu
    

Adminer: `http://localhost:8081`

# When database breaking changes happen

When major changes are made to the Django models (inform your team mates), the old imported database might not work with the new changes. Then the easiest way to fix your development environment is this:

Stop the running containers:

`$ docker-compose down` or simply Ctrl+C if run with the command mentioned previously

Remove the `postgres` container:

`$ docker rm lopokulu_postgres_1`

Remove the database volume:

`$ docker volume rm lopokulu_lopokulu-dev-data`

Then you run spin up the containers again, and you have to import the sqldump `local-dev-data.sql` again on the Adminer interface.