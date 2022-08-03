The stops table provides the stops on the transit line itineraries. 
The stops table may contain the following fields (when a field is missing, its default value is used for all stops): 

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
    <td>STOP</td>
    <td>Transit line stop. Stops on a line must be indexed sequentially, without interruptions</td>
    <td>&#10004;</td>
    <td></td>
   <tr>
    <td>NODE</td>
    <td>Node number of the line stop<sup>*</sup></td>
    <td>&#10004;</td>
    <td></td>
   <tr>
    <td>DWELLTIME</td>
    <td>Time spend at the line stop. The stop specific dwell time is added to the line specific dwell time specified in the lines table</td>
    <td></td>
    <td>0</td>
 </tbody>
</table> 

<sup>*</sup> An offset (specified by the <a href="https://github.com/transportmodelling/PTSKIM/wiki/Control-File">OFFSET-setting</a>) is subtracted from the node numbers read from file. In this way, it is possible to use the same transit network with different numbers of zones.