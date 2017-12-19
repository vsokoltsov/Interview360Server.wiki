## Installation

* `docker-compose up`
* in another terminal `docker-compose run --rm db bash`
* `psql -U postgres`
* `CREATE DATABASE interview_manager;`

## Run server

* Django server with `ipdb` debug - `docker-compose run --service-ports --rm app python app/manage.py runserver 0.0.0.0:80`
* Watching logs of other services - `docker-compose logs -f`

**NOTICE**: The `vm.max_map_count` kernel of `elasticsearch` setting needs to be set to at least
262144 for production use. Depending on your platform:
* `docker-machine ssh`
* `sudo sysctl -w vm.max_map_count=262144`

## Environment variables

* create `.env` file with the same keys as `.env.sample`in the root.


## Testing

* `docker-compose run --rm app bash -c "cd app && python manage.py test"`

* Create file `secrets.yaml` in `/app/app` folder, where all your environment variables would be allocated

## Continuous Integration (CircleCI)

* Create pull-request and wait for the check.