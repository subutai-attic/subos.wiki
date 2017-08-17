With Subutai it is possible to deploy CDN cache node based on pre-configured nginx proxy by following those steps (presuming, that Subutai management is already deployed):
1) Create environment with single container from `cdn-cache` template. It is better to use "huge" size or custom one with disk quota at least 30Gb
2) Create portmap forwarding between RH's and container's tcp port 8443. If this feature is not available in management UI, run `subutai map tcp -i <container ip>:8443 -e 8443` in RH console  
3) If you have subutai CDN ssl certificate (.key and .crt), put it inside the container filesystem to `/etc/nginx/ssl/` directory, otherwise "Certificate not trusted" warnings will show up everywhere.      

After those steps you may reconfigure local DNS or `/etc/hosts` file to return RH IP-address for cdn.subut.ai domain.