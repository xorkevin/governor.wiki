# Setup

- Install Docker
  - `sudo pacman -S docker`
  - `sudo usermod -a -G docker <username>`
- Mock local services
  - start: `make devup`
  - stop: `make devdown`
- Run app in development mode
  - `make dev`
- Setup app from cli
  - `make devsetup`
