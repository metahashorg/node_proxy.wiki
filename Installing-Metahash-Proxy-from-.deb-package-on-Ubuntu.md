1. Download `metahash-proxy_1.4.deb` file from the last release by following the link: https://github.com/metahashorg/node_proxy/releases

2. Run
```shell
sudo dpkg -i metahash-proxy_1.4.deb
```
As a result, proxy will be installed in `/opt/proxy`

3. Add your private key to `/opt/proxy/proxy_key` file in HEX format. Click [here](https://metahash.readme.io/docs/server-setup-faq#section-where-to-get-the-private-keys-proxy_key) for a information about where to get the private key. Please note, config file is already configured for the main-net.

4. Start proxy
```shell
cd /opt/proxy ; ./proxy.sh start
```

