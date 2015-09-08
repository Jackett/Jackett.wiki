```
[Unit]
Description=Jackett Daemon
After=network.target

[Service]
User=[user]
Restart=always
RestartSec=5
Type=simple
ExecStart=/usr/bin/mono --debug /opt/Jackett/Jackett.console.exe
TimeoutStopSec=20

[Install]
WantedBy=multi-user.target
```

Discussion https://github.com/zone117x/Jackett/issues/36