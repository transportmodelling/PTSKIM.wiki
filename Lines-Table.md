The lines table provides the transit lines available in the transit network. 
The lines table may contain the following fields (when a field is missing, its default value is used for all lines):

<table border="1">
 <col style="width:15%">
 <col style="width:50%">
 <col style="width:20%">
 <col style="width:15%">
 <thead>
  <tr>
    <td><b>Field Name</b></td>
    <td><b>Description</b></td>
    <td><b>Required</b></td>
    <td><b>Default</b></td>
   </tr>
 </thead>
 <tbody>
   <tr>
    <td>LINE</td>
    <td>Line number of the transit line</td>
    <td>&#10004;</td>
    <td></td>
   <tr>
    <td>HEADWAY</td>
    <td>Time between two line departures. A zero value indicates the line is not available</td>
    <td>&#10004;</td>
    <td></td>
   <tr>
    <td>REVERSE</td>
    <td>Line number of the reverse line. The stop and segments tables may contain data for one direction only. A value less or equal to zero indicates a oneway line</td>
    <td></td>
    <td>0</td>
   <tr>
    <td>CIRCULAR</td>
    <td>Indicates whether the line is circular (T) or not (F). A circular line contains an additional segment between the last and the first stop</td>
    <td></td>
    <td>F</td>
   <tr>
    <td>PENALTY</td>
    <td>Boarding penalty for the transit line. The line specific boarding penalty is added to the user class specific boarding penalty specified in the control file</td>
    <td></td>
    <td>0</td>
   <tr>
    <td>DWELLTIME</td>
    <td>Time spend at line stops. The line specific dwell time is added to the stop specific dwell time specified in the stops table</td>
    <td></td>
    <td>0</td>
   <tr>
    <td>SPEED</td>
    <td>Travel speed on the transit line. It is used to calculate time or distance of the line segments</td>
    <td>When the STD-setting in the control file has the value TS or TD</td>
    <td></td>
   <tr>
    <td>CAPCITY</td>
    <td>Total line capacity (standing or seated)</td>
    <td></td>
    <td>&infin;</td>
   <tr>
    <td>SEATS</td>
    <td>Number of seats</td>
    <td></td>
    <td>&infin;</td>
   <tr>
    <td>NAME</td>
    <td>Name of the transit line</td>
    <td></td>
    <td></td>
 </tbody>
</table> 
 