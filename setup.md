# Setup

- Install Docker
  - `sudo pacman -S docker`
  - `sudo usermod -a -G docker <username>`
- Mock local services
  - setup: `make setup`
  - start: `make restart`
  - stop: `make stop`
- Run app in development mode
  - `make dev`
- Manage app in docker
  - build and run: `make docker`
  - stop: `make docker-stop`
