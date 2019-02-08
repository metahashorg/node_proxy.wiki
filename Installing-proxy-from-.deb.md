## Installing metahash proxy from .deb package on Ubuntu

1. Download файл `metahash-proxy_1.4.deb` from последнего релиза по ссылке: https://github.com/metahashorg/node_proxy/releases
2. Убедитесь, что папка `/opt/proxy` пуста или отсутствует 
2. Install `sudo dpkg -i metahash-proxy_1.4.deb`. В результате Proxy will be installed in `/opt/proxy`
3. Add your private key to `/opt/proxy/private_key` file. Обратите внимание, конфигурационный файл уже настроен для main-сети.
4. Start proxy with `cd /opt/proxy/proxy.sh start`

