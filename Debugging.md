If your AlexaPi isn't running on startup you can check the log for errors. 
If you're on systemd, run 

`sudo journalctl -u AlexaPi.service`, 

if you've stuck to the classic, run 

`sudo less /var/log/AlexaPi.log`.

For better debugging, stop the AlexaPi service and run AlexaPi interactively in debug mode like this:

`/opt/AlexaPi/src/main.py -d`

You can set various things in the configuration file. 
If you installed into _/opt_ as recommended, it is _/etc/opt/AlexaPi/config.yaml_. 
If you installed elsewhere, the file _config.yaml_ is in your _AlexaPi/src_ directory.