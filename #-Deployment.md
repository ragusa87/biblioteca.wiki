Run the script below to deploy a specific branch to your server.
This will create a downtime, please use something more robust for production.


```bash
#/bin/bash
set -xe
SCRIPT_DIR=$( cd -- "$( dirname -- "${BASH_SOURCE[0]}" )" &> /dev/null && pwd )
BRANCH=${1:-main}
STEP=${2:-all}
cd $SCRIPT_DIR
git fetch
git reset --hard origin/${BRANCH}
rm -Rf var/cache
if [[ "$STEP" = "fast" ]]; then
 exit
fi

docker compose run  biblioteca composer install
docker compose run  biblioteca bin/console doctrine:migration:migrate -n
docker compose run  biblioteca npm install
docker compose run  biblioteca npm run build
docker compose run  biblioteca bin/console typesense:create
docker compose run  biblioteca bin/console typesense:import
docker compose up -d --force-recreate --remove-orphans

```