VESTA frontend setup
================================================================================

Instructions for setting up the VESTA application frontend for clinical genomics. 
The system comprises two machines (VMs or physical). The first one hosts the 
processing backend, and the database and listens to API calls from the front-end. 
The second one hosts the front-end (appsmith).

# Prerequisites

## System packages

The following system packages are required on both machines.

```
sudo apt update
sudo apt upgrade
sudo apt install apt-transport-https software-properties-common dirmngr \
    build-essential zlib1g-dev libdb-dev libcurl4-openssl-dev libssl-dev \
    libxml2-dev apache2 libsodium-dev
```

## Docker

The FGF-LIMS frontend runs on [appsmith](https://www.appsmith.com/) which runs
with [Docker](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).

```
# Add repo
sudo apt-get update
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install
sudo apt-get install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose docker-compose-plugin

# Test
sudo docker run hello-world

# Add the current user to the docker group so as not to run with sudo each time
sudo usermod -aG docker `whoami`

# Restart your session
```

## appsmith

We install [appsmith](https://www.appsmith.com/) in the front-end machine. We
follow the instructions [here](https://docs.appsmith.com/getting-started/setup/installation-guides/docker)
assuming that Docker is installed as mentioned above.

**IMPORTANT**: The new version of `docker-compose` does not start as mentioned
in appsmith docs but rather:

```
docker compose up -d
```

### Optional

In order to run the application in a web address more "independent" of appsmith
routing, apache should be configured to listen to the default port and appsmith
to another port which will not be visible to the end user. Then the application
can be embedded in an `iframe`:

```
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>FGF-LIMS</title>
</head>
<body>
  <iframe id="embeddedAppsmith" src="APPSMITH_EMBED_ADDRESS" 
  scrolling="yes" seamless="seamless" frameBorder="0" style="display:block; width:100%; height:100vh;"></iframe>
</body>
</html>
```

Add more on the above...
