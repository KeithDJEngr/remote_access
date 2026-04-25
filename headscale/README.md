# Use
docker compose up -d


# Setup - headscale + nginx proxy manager
mkdir headscale
copy docker-compose
mdkir {config,lib}
touch config/db.sqlite
wget -O config/config.yaml https://raw.githubusercontent.com/juanfont/headscale/main/config-example.yaml
---> Now modify listen_addr and server_url
## Then you need reverse proxy


# For ref
https://headscale.net/stable/setup/install/container/

https://wiki.opensourceisawesome.com/books/headscale-for-wireguard/page/headscale-tailscale-clients
https://computingforgeeks.com/how-to-run-headscale-with-ui-in-docker-container/
https://youtu.be/ofVyohBLuPg?si=acEK3C8FW-dwOLaN
