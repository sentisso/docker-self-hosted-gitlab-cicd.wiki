## Pre-notes
1. There's going to be a few individual `docker-compose-__.yml` file examples. So you can either continuously merge them into one final `docker-compose.yml` file or keep them separated. Which ever suits you.
2. **used constants:**
   - `/opt/gitlab/` - I'll assume that all the configuration files and/or installed stuff will be at the "root" folder `/opt/gitlab/`, because it seems like the right place to put all the configuration at. So you can either choose your own "root" folder or just accept this one.
   - `mydomain.com` - this domain name will be used as an example. You need to replace it everywhere with your own, already existing, domain name. The steps that include `mydomain.com` will be marked with "(👷 contains `mydomain.com`)".
3. Lines with the ➡️ emoji are the actual steps to take, everything else are just useful notes.

## 1. Install Docker (with compose)
1. Install Docker engine<br>
:arrow_right: https://docs.docker.com/engine/install/

2. Install Docker compose<br>
:arrow_right: https://docs.docker.com/compose/install/

3. Create a common Docker network `gitlab`<br>
:arrow_right: `$ docker network create -d bridge gitlab`

## 2. Setup nginx-proxy and SSL
This will allow you to easily expose the container services under different (sub)domain names on the same server _(all under SSL thanks to Let's encrypt)_.<br>

Take note of the vhost volume at the bottom of the compose file. This configuration syncs the local folder `/opt/gitlab/nginx/vhost.d/` with the nginx containers. This allows for easy use of [custom nginx configuration per-VIRTUAL_HOST](https://github.com/nginx-proxy/nginx-proxy#per-virtual_host) if needed.

:arrow_right: [docker-compose-nginx-proxy.yml](../blob/main/docker-compose-nginx-proxy.yml)

**Sources:**
- https://github.com/nginx-proxy/nginx-proxy
- https://github.com/nginx-proxy/acme-companion/blob/main/docs/Docker-Compose.md


## 2. Install GitLab using Docker compose
1. Set up the volumes location<br>
➡️ https://docs.gitlab.com/ee/install/docker.html#set-up-the-volumes-location

2. Install GitLab using Docker Compose<br>
➡️ [docker-compose-gitlab.yml](../blob/main/docker-compose-gitlab.yml) (👷 contains `mydomain.com`)

3. Check the public accessibility at your domain

4. Get the root password
➡️ Check the `initial_root_password` file via `sudo cat /srv/gitlab/config/initial_root_password`, it should include the root password that you can use for logging in to the "root" account.

**Sources:**
- https://docs.gitlab.com/ee/install/docker.html#install-gitlab-using-docker-compose