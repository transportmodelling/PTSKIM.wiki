The control file is passed as a command line argument to the PTSKIM program. 

| Control file key 	| Description                                                              	|
|:-----------------	|:-------------------------------------------------------------------------	|
| NZONES           	| Number of zones                                                          	|
| NNODES           	| Number of nodes                                                          	|
| NCLASS           	| Number of userclasses                                                    	|
| VOT              	| List of Value of Times per userclass (comma separated)                   	|
| TOD              	| Time of Day                                                              	|
| LOAD             	| 0/1 flag that indicates whether or not trip matrices will be assigned 	|
| SKIM             	| List of skim variables (comma separated)                                 	|
| OFFSET           	| Node number offset in transit lines input file                           	|
| LINES            	| Transit lines input file                                                 	|
| LOS              	| Non-transit level of service input file                                  	|
| TRIPS<userclass> 	| Trips input file for userclass <userclass>                               	|
| SKIM<userclass>  	| Skim output file for userclass <userclass>                               	|
| LOADS            	| Loaded transit network output file                                       	|