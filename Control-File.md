The control file is passed as a command line argument to the PTSKIM program. 

| Control file key 	| Description                                                              	|
|:-----------------	|:-------------------------------------------------------------------------	|
| NZONES           	| Number of zones                                                          	|
| NNODES           	| Number of nodes                                                          	|
| NCLASS           	| Number of userclasses                                                    	|
| VOT              	| List of [Value of Times](https://en.wikipedia.org/wiki/Value_of_time) per userclass (comma separated)|
| TOD              	| Time of Day                                                              	|
| LOAD             	| 0/1 flag that indicates whether or not trip matrices will be assigned 	|
| SKIM             	| List of [skim variables](https://github.com/transportmodelling/PTSKIM/wiki/Skim-Variables) (comma separated)|
| OFFSET           	| Node number offset in transit lines input file                           	|
| LINES            	| Transit lines input file                                                 	|
| LOS              	| Non-transit level of service input file                                  	|
| TRIPS1    	        | Trips input file for userclass 1                               	        |
| TRIPS2                | Trips input file for userclass 2                                              |
| ...                   | ...                                                                           |
| SKIM1  	        | Skim output file for userclass 1                               	        |
| SKIM2                 | Skim output file for userclass 2                                              |
| ...                   | ...                                                                           |
| LOADS            	| Loaded transit network output file                                       	|