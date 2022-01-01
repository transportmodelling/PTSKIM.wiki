The segments table provides level of service data for transit line segments. A transit line segment is the part of a transit line between two consecutive stops of its itinerary (the *i*'th segment refers to the segment beween stop *i* and stop *i+1*). For a circular line the number of segments equals the number of stops (the last segment refers to the line part between the last stop and the first stop). Non circular lines have one segment less. 

The segments table may contain the following fields (when a field is missing, its default value is used for all segments): 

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
    <td>SEGMENT</td>
    <td>Transit line segment. Segments on a line must be indexed sequentially, without interruptions</td>
    <td>&#10004;</td>
    <td></td>
   <tr>
    <td>TIME</td>
    <td>Time on the line segment</td>
    <td>When the STD-setting in the control file has the value T,TD or TS</td>
    <td></td>
   <tr>
    <td>DIST</td>
    <td>Distance on the line segment</td>
    <td>When the STD-setting in the control file has the value TD or DS</td>
    <td>0</td>
   <tr>
    <td>COST</td>
    <td>Costs on the line segment</td>
    <td></td>
    <td>0</td>
 </tbody>
</table> 
