1. Download `metahash-proxy_1.4.deb` file from the last release by following the link: https://github.com/metahashorg/node_proxy/releases

2. Run
```shell
sudo dpkg -i metahash-proxy_1.4.deb
```
As a result, proxy will be installed in `/opt/proxy`

3. Add your private key to `/opt/proxy/private_key` file in HEX format. Please note, config file is already configured for the main-net.

4. Start proxy
```shell
cd /opt/proxy ; ./proxy.sh start
```

