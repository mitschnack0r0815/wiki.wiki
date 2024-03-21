compose.yml
```
services:
  swag:
    image: lscr.io/linuxserver/swag:latest
    container_name: swag
    cap_add:
      - NET_ADMIN
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - URL=n0ld.duckdns.org
      - VALIDATION=http
      #- SUBDOMAINS=www, #optional
      #- CERTPROVIDER= #optional
      #- DNSPLUGIN=cloudflare #optional
      #- PROPAGATION= #optional
      #- EMAIL= #optional
      #- ONLY_SUBDOMAINS=false #optional
      #- EXTRA_DOMAINS= #optional
      #- STAGING=false #optional
    volumes:
      - /path/to/swag/config:/config
    ports:
      - 443:443
      - 80:80 #optional (not rly)
    restart: unless-stopped
  duckdns:
    image: lscr.io/linuxserver/duckdns:latest
    container_name: duckdns
    network_mode: host #optional
    environment:
      - PUID=1000 #optional
      - PGID=1000 #optional
      - TZ=Etc/UTC #optional
      - SUBDOMAINS=n0ld
      - TOKEN=c6bd75b6-ae58-40fa-8316-48e96f9713a6
      - UPDATE_IP=ipv4 #optional
      - LOG_FILE=false #optional
    #volumes:
     # - /path/to/duckdns/config:/config #optional
    restart: unless-stopped
```