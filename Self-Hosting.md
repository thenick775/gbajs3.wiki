## Quick Setup

- for a quick local development setup, follow the commands in this [README section](https://github.com/thenick775/gbajs3?tab=readme-ov-file#getting-started)

## In depth hosting guide

To build the app ready for production, the process is similar to the quick setup, but with some slight modifications.

Supported deployment methods at this time out of the box are:
- docker compose
- docker swarm

Future work is being done to deploy on kubernetes platforms such as k3s.

### Building with Docker

- Clone this repo to your deployment server
   - ensure port `80`/`443` are exposed to the internet
   - You may shortcut the build steps if you build and store/pull images from a registry, bundled support for this is still in the works
- Run the`./bin/boostrap.sh;` script and follow the interactive prompts, say `n` to `Do you want to generate certificates at <CERT_DIR>`
- Modify the generated `.env` file to suit your local environment, services, local file mounts, and url locations
   - you can add and remove services from the `COMPOSE_FILE` env variable in the case that you are connecting to external services that are already running
- SSL is currently required
   - I recommend using `LetsEncrypt` with `certbot` to generate certificates
   - Set the `CERT_LOC`/`KEY_LOC` env variables to the certificate paths
- Once your env variables are set to your liking, you can build the images and run the services using one of the following methods:
   - `docker compose up --build`
   - `docker stack deploy --with-registry-auth -c docker-compose.yaml -c ./auth/docker-compose.yaml -c ./admin/docker-compose.yaml -c ./postgres/docker-compose.yaml -c ./gbajs3/docker-compose.yaml -c ./shepherd/docker-compose.yaml gbajs3` 
