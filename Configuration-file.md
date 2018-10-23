Configuration of AlexaPi is stored in a file called _config.yaml_, which as the extension suggests uses the [YAML](http://yaml.org/) format. AlexaPi looks for this file in several locations:
- _/etc/opt/AlexaPi_
- the _src_ subdirectory of _AlexaPi_ installation (_AlexaPi/src_)

The last existing file in this ordered list will be used. That means normally _/etc/opt/AlexaPi/config.yaml_ is used, but if you create _config.yaml_ in the latter paths, it will be used instead. 

Note: If you change the custom "wake" word under the pocketspinx: header, ensure this is entered in lowercase! 

For example, "Alexa" will not be recognised, however "alexa" will.