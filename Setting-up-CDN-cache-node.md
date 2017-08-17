With Subutai it is possible to deploy CDN cache node based on pre-configured nginx proxy by following those steps (presuming, that Subutai management is already deployed):
1) Create environment with single container from `cdn-cache` template. It is better to use at least "medium" size.
2) Create portmap forwarding between RH's and container's tcp port 8338. If this feature is not available in management UI, run `subutai map tcp -i <container ip>:8338 -e 8338` in RH console:  
![screenshot](https://user-images.githubusercontent.com/13515865/29417339-b44806b0-838a-11e7-9af2-a3fd01937926.png)

3) If you have subutai CDN ssl certificate (.key and .crt), put it inside the container filesystem to `/etc/nginx/ssl/` directory, otherwise "Certificate not trusted" warnings will show up everywhere.      



After those steps you may reconfigure local DNS or `/etc/hosts` file to return RH IP-address for cdn.subut.ai domain.

Note: due to nginx specificity - container restart may be needed if local CDN is not reachable after first start. URL to test - `https://<RH IP>:8338/kurjun/rest/raw/info`   

