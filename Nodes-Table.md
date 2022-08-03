The (optional) nodes table provides the stop coordinates. When the nodes table is specified, it also determines the number of nodes. When it is missing the number of nodes is specified by the <a href="https://github.com/transportmodelling/PTSKIM/wiki/Control-File">NNODES-setting</a>.
 
The nodes table must contain the following fields:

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
    <td>The node number<sup>*</sup>. Node numbers must increase sequentially, starting from the number of zones plus 1.
   </td>
   <tr>
    <td>XCOORD</td>
    <td>The X-coordinate of the stop
   </td>
   <tr>
    <td>YCOORD</td>
    <td>The Y-coordinate of the stop
   </td>
 </tbody>
</table>

<sup>*</sup> An offset (specified by the <a href="https://github.com/transportmodelling/PTSKIM/wiki/Control-File">OFFSET-setting</a>) is subtracted from the node numbers read from file. In this way, it is possible to use the same transit network with different numbers of zones.