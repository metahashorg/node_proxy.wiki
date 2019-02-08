## Installing metahash proxy from .deb package on Ubuntu

1. Download `metahash-proxy_1.4.deb` file from the last release by following the link: https://github.com/metahashorg/node_proxy/releases
2. Make sure that `/opt/proxy` folder is empty or there is no this folder.
3. Install `sudo dpkg -i metahash-proxy_1.4.deb`. As a result, proxy will be installed in `/opt/proxy`
4. Add your private key to `/opt/proxy/private_key` file. Please note, config file is already configured for the main-net.
5. Start proxy with `cd /opt/proxy/proxy.sh start`

