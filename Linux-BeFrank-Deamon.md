# Create linux service to start befrankd

On this page you will find description how to run befrankd with JSON PRC as linux service. Ubuntu server 16.04 is used here, but this description you can be applied to any of the linux versions with small changes.

1. Download latest linux version of befrank:

```
wget https://github.com/befrank-project/befrank/releases/download/befrank.1.0.0_linux_x86_64.zip
```

2. Unpack it to directory ``/opt/befrank/``:

```
sudo mkdir /opt/befrank/
sudo unzip befrank-1.0.0_linux_x86_64.zip -d /opt/befrank/
sudo rm befrank-1.0.0_linux_x86_64.zip
```

3. To start service we will use user _befrank_, so lets create it and manage permissions:

```
sudo useradd befrank
sudo groupadd befrank
sudo usermod -a -G befrank befrank
sudo chgrp -R befrank /opt/befrank/
sudo chmod -R 770 /opt/befrank/
```

4. Create log file and add permision to write it:

```
sudo touch /var/log/befrankd
sudo chgrp -R befrank /var/log/befrankd
sudo chmod -R 770 /var/log/befrankd
```

5. Lets check if everything is ok. Try to run daemon with _befrank_ user permission:

```
sudo -u befrank /opt/befrank/befrankd --data-dir=/opt/befrank/.befrank --log-file=/var/log/befrankd --restricted-rpc --enable-cors=* --enable-blockchain-indexes --rpc-bind-ip=0.0.0.0 --rpc-bind-port=18322
```

If you are facing errors, you could run the befrank node with debug:
```
sudo -u befrank /opt/befrank/befrankd --restricted-rpc --enable-cors=*  --enable-blockchain-indexes --rpc-bind-ip=0.0.0.0 --rpc-bind-port=18322 --log-level=4 
````

Stop it via entering `exit` inside daemon session.

6. To autostart _befrankd_ daemon, we need to create service file in ``/etc/systemd/system:``

```
nano /etc/systemd/system/befrankd.service
```

```
[Unit]
Description=befrankd
Documentation=http://getfrank.be
After=syslog.target

[Service]
User=befrank
ExecStart=/opt/befrank/befrankd --data-dir=/opt/befrank/.befrank --log-file=/var/log/befrankd --restricted-rpc --enable-cors=*  --enable-blockchain-indexes --rpc-bind-ip=0.0.0.0 --rpc-bind-port=18322
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```
8. Run service:

```
sudo systemctl daemon-reload
sudo systemctl enable befrankd.service
sudo systemctl start befrankd.service
```

9. To check service status:

```
systemctl status befrankd.service
```

```
● befrankd.service - befrankd
   Loaded: loaded (/etc/systemd/system/befrankd.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2018-9-23 10:44:28 CET; 48min ago
     Docs: http://getfrank.be
 Main PID: 14788 (befrankd)
   CGroup: /system.slice/befrankd.service
           └─14788 /opt/befrank/befrankd --data-dir=/opt/befrank/.befrank --log-file=/var/log/befrankd --restricted-rpc --rpc-bind-ip=0.0.0.0
lines 1-7/7 (END)
```

And check your befrank masternode from browser:
http://localhost:18322/getinfo

You should see something like

```
{"alreadyGeneratedCoins":4503332933845,"alt_blocks_count":0,"difficulty":2923699528,"fee_address":"","grey_peerlist_size":203,"height":156878,"incoming_connections_count":0,"last_known_block_index":156877,"moneySupply":10000000000000,"outgoing_connections_count":6,"rpc_connections_count":0,"start_time":0,"status":"OK","top_block_hash":"","tx_count":66889,"tx_pool_size":3,"version":"","white_peerlist_size":96}"