## Device support
|               device → device_platform ↓ 	| Raspberry Pi 	| Orange Pi / A20 or H3 boards 	| C.H.I.P.         	| Desktops 	| NOTES                                                            	|
|------------------------------------------	|:------------:	|:----------------------------:	|:----------------:	|:--------:	|------------------------------------------------------------------	|
| raspberrypi                              	|      OK      	|               ~              	|     ~            	|     ~    	| can be run on any device with fakeRPiGPIO (for development only) 	|
| orangepi                                 	|       X      	|         OK under root        	|     X            	|     X    	|                                                                  	|
| chip                                     	|       X      	|              X               	|   OK under root  	|     X    	|                                                                  	|
| desktop                                  	|       ~      	|               ~              	|     ~            	|     ~    	| only interactively                                               	|
| magicmirror                                   |      OK       |               ~               |     ~                |     ~         | Should run on any device as it is only web based but is untested.     |
| dummy                                    	|      OK      	|              OK              	|    OK            	|     OK   	|                                                                  	|

~ means you should check the _NOTES_ column for explanation / details

## Feature support (with respect to the _common_ config section)
|               device_platform ↓ feature → 	| should_confirm_trigger 	| long_press 	|
|-------------------------------------------	|:----------------------:	|:----------:	|
| raspberrypi                               	|           OK           	|     OK     	|
| orangepi                                  	|           OK           	|     OK     	|
| chip                                  	|           OK           	|     OK     	|
| desktop                                   	|           OK           	|      X     	|
| magicmirror                                   |           OK                  |      X        |
| dummy                                     	|            X           	|      X     	|

For platform-specific features like push button, LEDs, etc. see the configuration file template.