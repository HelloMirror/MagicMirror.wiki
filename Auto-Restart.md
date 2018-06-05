## pm2

- pm2 install

```
sudo npm install -g pm2
```

- pm2 start
```
pm2 start [file]
```

- pm2 stop
```
pm2 stop [name]
```

- pm2 delete
```
pm2 delete [name]
```

- pm2 restart
```
pm2 restart [name]
```

- pm2 save
```
pm2 save
```

## Magic Mirror Autostart
```
cd ~/MagicMirror/installers/
chmod +x pm2_MagicMirror.json
chmod +x py.sh
pm2 start pm2_MagicMirror.json
pm2 start py.sh
pm2 save
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u pi --hp /home/pi
```