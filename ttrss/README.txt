# set up podman as root
apt-get install --reinstall -y podman
apt-get install --reinstall -y podman-docker 
apt-get install --reinstall -y podman-compose
apt-get install --reinstall -y slirp4netns
apt-get install --reinstall -y buildah skopeo
apt-get install --reinstall -y apache2-utils  # for http-level password protection

# as user
sudo sysctl net.ipv4.ip_unprivileged_port_start=80
sysctl net.ipv4.ip_unprivileged_port_start (needs to be 80)
sudo loginctl enable-linger surratta

# if it reverts after reboot, persist it:
echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/99-rootless-ports.conf
sudo sysctl --system

systemctl --user enable --now podman.socket
systemctl --user status podman.socket

# bring it up
podman-compose up -d

# tear it down
podman-compose down

# other stuff
podman attach ttrss-web
podman compose ps
podman compose up -d
podman compose up -d db app web
podman exec -it ttrss_traefik_1 ls -l /letsencrypt
podman exec -it ttrss_traefik_1 sh
podman generate systemd --new --files --name ttrss
podman images 
podman info
podman info --format '{{.Host.Security.Rootless}}'
podman inspect ttrss_web-nginx_1 | jq '.[0].NetworkSettings.Networks'
podman inspect ttrss_web_1
podman inspect ttrss_web_1 | grep -i domain
podman inspect web --format '{{.State.Health.Log}}'
podman login docker.io
podman logs  ttrss_web-nginx_1 
podman logs --since 20m ttrss_traefik_1 
podman logs -f --since 20m ttrss_web_1 
podman machine 
podman machine list
podman machine stop
podman network inspect podman
podman network inspect podman | jq -r '.[0].subnets[0].gateway'
podman network ls
podman network prune -f
podman network rm ttrss_default
podman ps
podman ps --format "table {{.Names}}\t{{.Image}}"
podman run --rm hello-world
podman system reset
podman volume inspect letsencrypt
podman volume inspect ttrss_app | jq -r '.[0].Mountpoint'
podman volume inspect ttrss_letsencrypt
podman volume ls
podman volume rm ttrss_db 
podman-compose down
podman-compose exec app ping db
podman-compose exec web-nginx ping app
podman-compose exec web-nginx ping app
podman-compose restart
podman-compose restart web
podman-compose up -d
podman-compose up -d app
podman-compose up -d db
podman-compose up -d db app
podman-compose up -d db app web
systemctl --user enable --now podman.socket
systemctl --user status podman.socket
