
# Table of Contents

1.  [Introduction](#org2d37a24)
2.  [Setup](#org66af51f)
3.  [Prerequisites](#org063d554)
    1.  [Docker](#org6a57e2a)
    2.  [Tailscale](#org29549db)
4.  [Services](#org25cdfb7)
    1.  [Portainer](#org7b91700)
    2.  [Nextcloud](#org7962e04)
    3.  [Nextcloud Whiteboard](#org4bb2922)
    4.  [Bitwarden](#org504bc7b)
    5.  [FreshRSS](#org31716eb)
    6.  [Super Productivity](#org26e79c5)
5.  [Backups](#org349d909)



<a id="org2d37a24"></a>

# Introduction

In this repository, I have listed all the steps I have taken to configure my Raspberry Pi 5 as a homelab server. This README file serves as documentation that I can get back to if I want to look something up. I hope this documentation/guide will be useful to others as well.


<a id="org66af51f"></a>

# Setup

-   **Device:** Raspberry Pi 5 Model B
-   **Memory:** 8GB RAM
-   **OS:** Debian GNU/Linux 13 (trixie) aarch64 &mdash; *This is Pi OS Lite (64-bit) which comes with no desktop environment*
-   **Storage:** (Official) Raspberry Pi Flash Drive 256GB


<a id="org063d554"></a>

# Prerequisites


<a id="org6a57e2a"></a>

## Docker

[Docker](https://www.docker.com/) is a free and open-source software that automates the deployment and running of containerised applications.

Installing Docker:

    curl -fsSL https://get.docker.com | sh

Testing Docker for correct operation:

    sudo docker run --rm hello-world

Adding the user to the docker group:

    sudo usermod -aG docker <my-username> # where my-username is the username of your account

Then exit and log back in to be added to the Docker group.


<a id="org29549db"></a>

## Tailscale

[Tailscale](https://tailscale.com/) is a free and open-source VPN service that allows you to connect all your devices. The free plan supports up to 100 devices and 3 users.

Installing Tailscale:

    curl -fsSL https://tailscale.com/install.sh | sh

Starting Tailscale:

    sudo tailscale up


<a id="org25cdfb7"></a>

# Services


<a id="org7b91700"></a>

## Portainer

[Portainer](https://github.com/portainer/portainer) is a web app which allows you to easily organise and manage all your containers.

To install Portainer, I followed this [guide](https://raspberrytips.com/portainer-on-raspberry-pi/).

Pulling the container:

    docker pull portainer/portainer-ce:latest

Starting Portainer using Docker:

    sudo docker run -d -p 9000:9000 --name=portainer_app --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest

Then Portainer can be accessed at `http://<my-hostname>:9000`, where `my-hostname` is the hostname of your Raspberry Pi.


<a id="org7962e04"></a>

## Nextcloud

[Nextcloud](https://nextcloud.com/) is a self-hosted productivity platform allowing you to sync your files, calendar, etc. Basically, it can replace the whole Google ecosystem (except the email service).

To install Nextcloud, I followed this [guide](https://www.youtube.com/watch?v=CHWHQFwxFcE) on YouTube.

Pulling the container:

    docker pull nextcloud

Creating a Docker network:

    docker network create --driver bridge nextcloud-net

Docker&rsquo;s default database is SQLite, but it is not recommended for extensive use. So, Postgres is used instead.

Starting the database (Postgres) container:

    docker run --name postgres -e POSTGRES_PASSWORD=<my-password> --network nextcloud-net -d postgres # where my-password is the password for the database

Running the Nextcloud container:

    docker run --name nextcloud -d -p 8080:80 -v /home/pi/nextcloud:/var/www/html --network nextcloud-net nextcloud

Nextcloud can be accessed at `https://<my-hostname>:8080`, where you will be prompted to create an account.

For Data folder use `/var/www/html/data`

Choose PostgreSQL for database and use `postgres` for username, database name and container name.

Use the password that you configured for the database when you ran the container.


<a id="org4bb2922"></a>

## Nextcloud Whiteboard

This is the official [Whiteboard app](https://github.com/nextcloud/whiteboard) for Nextcloud. It is an integration of [Excalidraw](https://github.com/excalidraw/excalidraw) into Nextcloud and supports drawing, writing text, etc. on an infinite canvas which features real-time collaboration. I have found it to be the best self-hosting solution for hand-written notes on iPad. The stylus support is excellent and the files are being updated instantly. There have been complaints that palm rejection on the iPad does not work so well, but I have not experienced any issues so far.

To install it, I just followed the instructions on Whiteboard&rsquo;s [Github](https://github.com/excalidraw/excalidraw).

Running the container:

    docker run -d --name nextcloud-whiteboard -e JWT_SECRET_KEY=<some-random-secret> -e NEXTCLOUD_URL=http://<my-hostname>:8080 -p 3002:3002 --restart unless-stopped ghcr.io/nextcloud-releases/whiteboard:stable # where some-random-secret a password of your choice, it will be needed later

Once the container is up and running, you can create a new whiteboard by going to Files > New > New whiteboard.

You will notice that there is a red WiFi icon in the bottom right corner indicating that you are currently offline. Indeed, the file cannot be shared among other devices, because the WebSocket server has not been configured yet. In order to configure it, you need to go to Administration Settings > Administration (Section) > Whiteboard. There you need to fill in the following information:

**WebSocket URL:** `http://<my-hotname>:3002`

**Shared Secret:** `<some-random-secret>`

After saving the settings, you should see a confirmation message upon successful configuration.


<a id="org504bc7b"></a>

## Bitwarden

[Bitwarden](https://bitwarden.com/) is a free and open-source password manager that allows you to store all of your passwords securely, and it is available on all platforms. Unfortunately, there is no official support for ARM-based server (yet). [Vaultwarden](https://github.com/dani-garcia/vaultwarden) is an alternative server implementation, which requires minimal resources, and it can easily be deployed on Raspberry Pi.

To install Vaultwarden, I followed this [guide](https://raspberrytips.com/install-bitwarden-on-raspberry-pi/).

Pulling the container:

    docker pull vaultwarden/server:latest

Using Bitwarden/Vaultwarden requires HTTPS. So, I followed this [guide](https://www.xda-developers.com/enabled-https-secure-self-hosted-apps-tailscale/) to generate a free TLS Certificate using Tailscale. Note that the certificates are valid for 90 days.

First, enable HTTPS in the settings. This can be found in the DNS tab of the admin console.

Then on the Raspberry Pi generate the certificate using the following command:

    sudo tailscale cert <machine-name>.<tailnet-name>.ts.net # machine-name is Raspberry's hostname by default, tailnet-name can be modified to make it easier to remember

You should see two files: `.cert` and `.key`

Transfer the generated files to the `/ssl/keys` folder.

The Vaultwarden container can finally be deployed to support HTTPS, by passing the `.key` and `.cert` files to &ldquo;Rocket&rdquo;:

    docker run -d -e ROCKET_TLS='{certs="/ssl/<machine-name>.<tailnet-name>.ts.net.cert",key="/ssl/<machine-name>.<tailnet-name>.ts.net.key"}' -v /ssl/keys/:/ssl/ -v /vw-data/:/data/ -p 443:80 vaultwarden/server:latest

**Update:** I discovered later that there is an easier way to do this. It can also be applied to any other docker container:

    sudo tailscale serve --bg --https=8443 http://127.0.0.1:<port> # where port is the assigned http port via the docker command or portainer

More information about the `serve` command may be found [here](https://tailscale.com/docs/reference/tailscale-cli/serve).


<a id="org31716eb"></a>

## FreshRSS


<a id="org26e79c5"></a>

## Super Productivity

[Super Productivity](https://github.com/super-productivity/super-productivity) is a ToDo list app with time boxing and time tracking capabilities. ToDos can be organised through different tags and projects. It supports integration with Trello, GitHub, Azure DevOps, etc.

No special setup for setting up the container was followed here; I just used portainer to pull and deploy the container using this [image](https://hub.docker.com/r/johannesjo/super-productivity/tags) (official).

Synchronisation is possible with SuperSync (beta), Dropbox or Nextcloud. In this setup, I used Nextcloud, but additional steps were required to allow super productivity to modify files.

In the first place, Super productivity needs permission to use WebDav. So, in the Administration Settings of Nextcloud, in the WebAppPassword section, SuperProducivity&rsquo;s URL needs to be added as an allowed origin for WebDav/CalDav requests.

Furthermore, configuring SuperProductivity Sync requires a separate app password (Nextcloud&rsquo;s won&rsquo;t work here). An app password can be generated in the Personal Settings of Nextcloud, in the Security section. Take note of the password, as it will be displayed only once. You can use the same password for all your devices.

Finally, make sure there is a folder in the root of your Nextcloud files having the same name as the one in the Sync Folder Path you specified in the configuration. SuperProductivity won&rsquo;t create the folder for you automatically.


<a id="org349d909"></a>

# Backups

I take backups by creating snapshots with [rsnapshot](https://rsnapshot.org/). This is a snapshot utility based on [rsync](https://linux.die.net/man/1/rsync) and can be used to take periodic backups of local or remote machines over ssh. It makes use of hard links in order to reduce disk space usage.

To configure rsnapshot, I followed this [guide](https://raspberrytips.com/rsnapshot-raspberry-pi/).

Once rsnapshot is installed, it can be configured by editing `/etc/rsnapshot.conf`.

The first step is to set the &ldquo;root&rdquo; directory where the snapshots are going to be saved:

    snapshot_root /media/angel/raspberry_backups

In this case, I use an external drive which has been mounted to `/media/angel`.

The next step is to set the number of backups to keep per backup level. Here I have replaced the following lines

    retain    alpha    6
    retain    beta     7
    retain    gamma    4

with those:

    #retain    daily      7
    retain    weekly     4
    #retain    monthly    6

Daily, weekly and monthly correspond to the levels of backup, while the numbers represent the number of snapshots that will be maintained before the first backup is replaced.

As you may have noticed, I have commented out the daily and weekly backup levels. For now I take backups manually once a week, so there is no need for multiple levels.

Lastly, we can select the folders we want to backup:

    ###############################
    ### BACKUP POINTS / SCRIPTS ###
    ###############################
    
    # LOCALHOST
    backup	/home/		localhost/
    backup	/etc/		localhost/
    backup	/usr/local/	localhost/
    backup	/var/lib/	localhost/
    backup	/opt/		localhost/

Once the necessary changes have been made, the configuration can be tested/validated by using the following command:

    sudo rsnapshot configtest

If the output is &ldquo;Syntax OK&rdquo;, it means that the configuration does not have any syntax errors.

Before taking your first backup, you can verify that all permissions have been configured correctly by running rsnapshot in dry-run mode:

    sudo rsnapshot -t daily

Finally, you can take backups by using the same command without the -t flag:

    sudo rsnapshot daily

The backups can be automated with [Cron](https://en.wikipedia.org/wiki/Cron). I have not done this yet, but if you are interested in configuring it, you can follow the guide I mentioned earlier.

