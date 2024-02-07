# Installation Checklist

- [ ] Find machine or create a VM that meets the minimum requirements
- [ ] Choose an unused IP address
  - [ ] Ensure the IP address has no existing NAT rule in the firewall
- [ ] Install OS on physical box or VM
- [ ] Check that you can resolve domain names via 8.8.8.8 and 8.8.4.4 from the server
  - For example:
    ```
    host google.com 8.8.8.8
    ```
  - If not, check network configuration, or
  - Ensure firewall allows outbound DNS, or
  - Change `/etc/nginx/nginx.conf` `resolver` configuration to point to an allowed external DNS server
- [ ] SSH to the server from your workstation
  ```
  ssh username@server.ip.address
  ```
  - [ ] Switch to the root user
    ```
    su -
    ```
- [ ] Copy [setup-cache.sh](https://github.com/mcnc-clovett/nginx_lancache/blob/debian/setup-cache.sh) script to the server
- [ ] Run the script
  ```
  cat setup-cache.sh | sh
  ```
- [ ] Ensure the Netdata service is listening on port 19999 by visiting `http://server.ip.address:19999` with your browser
- [ ] If your internet connection is less than 1 gig,
  - uncomment all instances of the following directives in `/etc/nginx/nginx.conf`
    - `proxy_download_rate`
    - `proxy_upload_rate`
    - `proxy_buffering`
    - `proxy_limit_rate`
  - divide the megabits per second by 100 and set the following, for example 100mb/s internet connection would be:
    - `proxy_download_rate 1m;`
    - `proxy_upload_rate 1m;`
    - `proxy_limit_rate 1m;`