The (optional) zones table provides the zone coordinates. When the zones table is specified, it also determines the number of zones. When it is missing the number of zones is specified by the <a href="https://github.com/transportmodelling/PTSKIM/wiki/Control-File">NZONES-setting</a>.
 
The zones table must contain the following fields:

<table border="1">
 <col style="width:50%">
 <col style="width:50%">
 <thead>
  <tr>
    <td><b>Field Name</b></td>
    <td><b>Description</b></td>
   </tr>
 </thead>
 <tbody>
   <tr>
    <td>NODE</td>
    <td>The zone number. Zone numbers must increase sequentially, starting from 1.
   </td>
   <tr>
    <td>XCOORD</td>
    <td>The X-coordinate of the zone
   </td>
   <tr>
    <td>YCOORD</td>
    <td>The Y-coordinate of the zone
   </td>
 </tbody>
</table> 
 