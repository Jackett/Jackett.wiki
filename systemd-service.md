To automatically start Jackett as a systemd service you have to create create the following service file (e.g. /etc/systemd/system/jackett.service):

```ini
[Unit]
Description=Jackett Daemon
After=network.target

[Service]
WorkingDirectory=/opt/jackett/Jackett/
User=jackett
ExecStart=/usr/bin/mono --debug JackettConsole.exe --NoRestart
Restart=always
RestartSec=2
Type=simple
TimeoutStopSec=5
SyslogIdentifier=jackett

[Install]
WantedBy=multi-user.target
```
Adjust the WorkingDirectory and User options in the Service section according to your install location and system user which is supposed to run Jackett.

Jackett is started with the --NoRestart option (supported since v0.7.898) to prevent Jackett from restarting itself during updates. During updates Jackett will kill the old process and systemd will restart Jackett (Restart=always).

After saving the file you've to reload systemd using `systemctl daemon-reload`

Now you should be able to start/stop/restart the service using `systemctl start/stop/restart jackett`

To check the status use `systemctl status jackett`

To enable automatic startup on system boot run `systemctl enable jackett`

If there's a problem you can attach to the Jackett output using `journalctl -fa -n 100 -u jackett`