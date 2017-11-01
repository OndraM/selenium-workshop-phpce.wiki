## Setting up local development environment

```sh
cd [your projects directory]
git clone git@github.com:OndraM/selenium-workshop-phpce
cd selenium-workshop-phpce
git checkout step-0
composer install
```

### Start docker
```sh
docker run -p 4444:4444 -p 5900:5900 selenium/standalone-chrome-debug:3.6.0
```

```sh
vncviewer 127.0.0.1:5900 # on Linux
open vnc://127.0.0.1:5900 # on Mac

```

### Or start selenium locally
See [README](https://github.com/OndraM/selenium-workshop-phpce#b-classic-setup-only-steps-). 

## Steward help
```sh
vendor/bin/steward run --help
```
## Start tests via Steward
```sh
vendor/bin/steward run staging chrome -vvv
```