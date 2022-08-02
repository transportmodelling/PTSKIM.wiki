The control file contains the settings to be used by the PTSKIM application and is passed as a command line argument to the PTSKIM program. Settings are provided as key-value pairs, using a colon to separate the key and value.

<table border="1">
 <col style="width:15%">
 <col style="width:10%">
 <col style="width:75%">
 <thead>
  <tr>
    <td><b>Control file key</b></td>
    <td><b>Default</b></td>
    <td><b>Description</b></td>
   </tr>
 </thead>
 <tbody>
   <tr>
    <td>NTHREADS</td>
    <td>0</td>
    <td>Number of threads. Zero or less indicates the number of processors that should remain unused</td>
   </tr>
   <tr>
    <td>NZONES</td>
    <td></td>
    <td>Number of zones (only used when ZONES is empty)</td>
   </tr>
   <tr>
    <td>NNODES</td>
    <td></td>
    <td>Number of nodes (only used when NODES is empty)</td>
   </tr>
   <tr>
    <td>NCLASS</td>
    <td></td>
    <td>Number of userclasses</td>
   </tr>
   <tr>
    <td>STD</td>
    <td></td>
    <td>Speed-Time-Distance inputs:<br>
        T = Time from segments table (No distances)<br>
        TD = Time and distance from segments table<br>
        TS = Time from segments table, line speed from lines table (used to calculate distances)<br>
        DS = Distance from segments table, line speed from lines table (used to calculate times)<br>
    </td>
   </tr>
   <tr>
    <td>VOT</td>
    <td></td>
    <td>List of <a href="https://en.wikipedia.org/wiki/Value_of_time">Value of Times</a> per userclass (comma separated)</td>
   </tr>
   <tr>
    <td>PENALTY</td>
    <td>0</td>
    <td>Boarding penalty per userclass (comma separated). The user class specific boarding penalty is added to the line specific boarding penalty specified in the LINES table</td>
   </tr>
   <tr>
    <td>ACCDST</td>
    <td>&infin;</td>
    <td>Maximum access distance</td>
   </tr>
   <tr>
    <td>TRFDST</td>
    <td>&infin;</td>
    <td>Maximum transfer distance</td>
   </tr>
   <tr>
    <td>EGRDST</td>
    <td>&infin;</td>
    <td>Maximum egress distance</td>
   </tr>
   <tr>
    <td>AECROW</td>
    <td>0</td>
    <td>0/1 flag that indicates whether or not 'as the crow flies' distances are used to calculate the distance between a zone and a transit node</td>
   </tr>
   <tr>
    <td>TRFCROW</td>
    <td>0</td>
    <td>0/1 flag that indicates whether or not 'as the crow flies' distances are used to calculate the distance between transit nodes</td>
   </tr>
   <tr>
    <td>DETOUR</td>
    <td>1.0</td>
    <td>Detour factor applied to 'as the crow flies' distances</td>
   </tr>
   <tr>
    <td>SPEED</td>
    <td></td>
    <td>Speed used to calculate the time corresponding to 'as the crow flies' based distances</td>
   </tr>
   <tr>
    <td>LOAD</td>
    <td>0</td>
    <td>Number of network loading iterations<br>
        0 = No assignment (only skimming)<br>
        1 = Assignment without capacity constraints or crowding modelling<br>
        >1 = Assignment with capacity constraints or crowding modelling
   </td>
   </tr>
   <tr>
    <td>CROWD</td>
    <td>0,..,0</td>
    <td>List of crowding model per userclass (comma separated):<br>
        0 = No crowding modelling <br>
        1 = Crowding modelling according to Wardman and Whelan, for commuting trips<br>
        2 = Crowding modelling according to Wardman and Whelan, for other trips
    </td>
   </tr>
   <tr>
    <td>TRNSP</td>
    <td>0</td>
    <td>0/1 flag to indicate whether or not the transposed skim matrices should be saved to file</td>
   </tr>
   <tr>
    <td>SKIM</td>
    <td></td>
    <td>List of <a href="https://github.com/transportmodelling/PTSKIM/wiki/Skim-Variables">skim variables</a> (comma separated)</td>
   </tr>
   <tr>
    <td>OFFSET</td>
    <td>0</td>
    <td>Node number offset in transit lines input file</td>
   </tr>
   <tr>
    <td>ZONES</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Zones-Table">Zone coordinates (input) table</a></td>
   </tr>
   <tr>
    <td>NODES</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Nodes-Table">Stop coordinates (input) table</a></td>
   </tr>
   <tr>
    <td>LINES</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Lines-Table">Lines (input) table</a></td>
   </tr>
   <tr>
    <td>STOPS</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Stops-Table">Stops (input) table</a></td>
   </tr>
   <tr>
    <td>SEGMENTS</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Segments-Table">Segments (input) table</a></td>
   </tr>
   <tr>
    <td>LOS</td>
    <td></td>
    <td>Non-transit level of service input file</td>
   </tr>
   <tr>
    <td>TRIPS1</td>
    <td></td>
    <td>Trips input file for userclass 1</td>
   </tr>
   <tr>
    <td>TRIPS2</td>
    <td></td>
    <td>Trips input file for userclass 2</td>
   </tr>
   <tr>
    <td>...</td>
    <td></td>
    <td>...</td>
   </tr>
   <tr>
    <td>SKIM1</td>
    <td></td>
    <td>Skim output file for userclass 1</td>
   </tr>
   <tr>
    <td>SKIM2</td>
    <td></td>
    <td>Skim output file for userclass 2</td>
   </tr>
   <tr>
    <td>...</td>
    <td></td>
    <td>...</td>
   </tr>
   <tr>
    <td>BOARDS</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Boardings-and-Alightings-Table">Boardings and alightings (output) table</a></td>
   </tr>
   <tr>
    <td>VOLUMES</td>
    <td></td>
    <td><a href="https://github.com/transportmodelling/PTSKIM/wiki/Volumes-Table">Volumes (output) table</a></td>
   </tr>
   <tr>
    <td>LOG</td>
    <td></td>
    <td>Log file name</td>
   </tr>
 </tbody>
</table>