The control file contains the settings to be used by the PTSKIM application and is passed as a command line argument to the PTSKIM program. Settings are provided as key-value pairs, using a colon to separate the key and value.

| Control file key 	| Default | Description                                                              	|
|:-----------------	|:------- |:--------------------------------------------------------------------	|
| NTHREADS              | 0       | Number of threads. Zero or less indicates the number of processors that should remain unused|
| NZONES           	|         | Number of zones                                                          	|
| NNODES           	|         | Number of nodes                                                          	|
| NCLASS           	|         |Number of userclasses                                                    	|
| VOT              	|         |List of [Value of Times](https://en.wikipedia.org/wiki/Value_of_time) per userclass (comma separated)|
| TOD              	|         |Time of Day                                                              	|
| PENALTY               | 0       | Generic boarding penalty per userclass (comma separated), that is added to the line specific boarding penalties| 
| ACCDST                | Infinity|Maximum access distance                                                      |
| TRFDST                | Infinity| Maximum transfer distance                                                   |
| EGRDST                | Infinity| Maximum egress distance                                                     |
| AECROW                | 0       | 0/1 flag that indicates whether or not 'as the crow flies' distances are used to calculate the distance between a zone and a transit node|
| TRFCROW               | 0       | 0/1 flag that indicates whether or not 'as the crow flies' distances are used to calculate the distance between transit nodes|
| DETOUR                | 1.0     | Detour factor applied to 'as the crow flies' distances                      |
| SPEED                 |         | Speed used to calculate the time corresponding to 'as the crow flies' based distances| 
| LOAD             	| 0       | Number of network loading iterations (0 if no trip matrices will be assigned)|
| TRNSP                 | 0       | 0/1 flag to indicate whether or not the transposed skim matrices should be saved to file   |
| SKIM             	|         | List of [skim variables](https://github.com/transportmodelling/PTSKIM/wiki/Skim-Variables) (comma separated)|
| OFFSET           	| 0       | Node number offset in transit lines input file                           	|
| NODES                 |         | File containing node coordinates                                            |
| LINES            	|         | Transit lines input file                                                 	|
| LOS              	|         | Non-transit level of service input file                                  	|
| TRIPS1    	        |         | Trips input file for userclass 1                               	        |
| TRIPS2                |         | Trips input file for userclass 2                                            |
| ...                   |         | ...                                                                         |
| SKIM1  	        |         | Skim output file for userclass 1                               	        |
| SKIM2                 |         | Skim output file for userclass 2                                            |
| ...                   |         | ...                                                                         |
| LOADS            	|         | Loaded transit network output file                                       	|
| LOG                   |         | Log file name                                                               |