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
    libxml2-dev libsodium-dev apache2 certbot python3-certbot-apache
```

## Docker

The VESTA frontend runs on [appsmith](https://www.appsmith.com/) which runs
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
assuming that Docker is installed as mentioned above. **Note** that apache
should be stopped for the default configuration:

```
sudo service apache2 stop
```

**IMPORTANT**: The new version of `docker-compose` does not start as mentioned
in appsmith docs but rather:

```
docker compose up -d
```

## Other services, ports and embedding

In order to run the application in a web address more "independent" of appsmith
routing, apache should be configured to listen to the default port and appsmith
to another port which will not be visible to the end user. Then the application
can be embedded in an `iframe`. However, many firewalls restrict the access to
not well-known ports, therefore, to ensure access, reverse proxying should be
enabled, along with a few other modules:

```
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_html
sudo a2enmod headers

sudo systemctl restart apache2
```

Suppose that we want appsmith to listen to port `8181`. Then, the 
`docker-compose.yml` should look like:

```
services:
   appsmith:
     image: index.docker.io/appsmith/appsmith-ee
     container_name: appsmith
     ports:
         - "8181:80"
         - "443:443"
     volumes:
         - ./stacks:/appsmith-stacks
     restart: unless-stopped
```

Then, stop and restart appsmith:

```
docker compose down
docker compose up -d
```

Next, we setup reverse proxying in an apache virtual server, written in e.g.
`/etc/apache2/sites-available/appsmith.conf`:

```
<VirtualHost *:80>
    ServerName THE_IP_ADDRESS_OR_HOSTNAME

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8181/
    ProxyPassReverse / http://127.0.0.1:8181/

    ErrorLog ${APACHE_LOG_DIR}/appsmith_error.log
    CustomLog ${APACHE_LOG_DIR}/appsmith_access.log combined
</VirtualHost>
```

followed by

```
sudo a2ensite appsmith
sudo systemctl restart apache2
```

Then, the embedding can take place. Edit the file `/var/www/html/index.html`
(after making a backup of course!):

```
sudo mv /var/www/html/index.html /var/www/html/index.html.bak
sudo nano /var/www/html/index.html
```

and paste the following:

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

Everything should be in place now and VESTA accessible from the main IP address
or host name.

## Running inder HTTPS

In order to have SSL (the easiest way is to use Let's Encrypt), additional 
Apache modules must be enabled and certain modifications must be done in the 
config files. Note that in our case, the SSL funtionality of appsmith will not
work as we don't want all the appsmith studio exposed under the domain name.

Additional modules:

```
sudo a2enmod ssl

sudo systemctl restart apache2
```

The `docker-compose.yml` (remove listening to port 443):

```
services:
   appsmith:
     image: index.docker.io/appsmith/appsmith-ee
     container_name: appsmith
     ports:
         - "8181:80"
     volumes:
         - ./stacks:/appsmith-stacks
     restart: unless-stopped
```

Next, we setup reverse proxying in an apache virtual server, written in e.g.
`/etc/apache2/sites-available/vesta.conf`:

```
<VirtualHost *:80>
    ServerName vesta.edimo.gr
    ProxyPass "/vesta" "!"
    Alias "/vesta" "/var/www/vesta"

    <Directory "/var/www/vesta">
        Require all granted
    </Directory>

    ProxyPreserveHost On
    ProxyPass "/" "http://127.0.0.1:8181/"
    ProxyPassReverse "/" "http://127.0.0.1:8181/"
</VirtualHost>
```

This serves as the basis where `certbot` will operate. Then, restart Apache:

```
sudo systemctl reload apache2
```

We are now ready to create and deploy the Let's Encrypt certificate:

```
sudo certbot --apache -d vesta.edimo.gr
```
