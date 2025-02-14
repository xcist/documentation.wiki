## NURB File Format


For these phantoms, use<br>
<code>cfg.callback_projector = 'C_Projector_NCAT';</code><br>

Two programs, which are not part of CatSim, are used to produce phantoms in this format. These programs, developed by Paul Segars, et. al., are called NCAT and XCAT. Therefore, the resulting phantoms, and the functions associated with using them, often contain NCAT or XCAT in their names. Both NCAT and XCAT produce phantoms in the NURB format.<br>

<u>Note to GE’s academic collaborators</u>: To obtain the software required to produce NCAT phantoms, please contact Paul Segars at [paul.segars@duke.edu](https://radiology.duke.edu/profile/william-paul-segars).<br>

NCAT and XCAT phantoms are described in files with the .nrb extension. This format is used to specify non-uniform rational b-spline (NURBS) objects for use with the ncat projector. There are <i>m × n</i> control points that specify a mesh that controls the shape of the NURBS object.  For more information on NURBS, Wikipedia is a good resource. The files have a series of objects, with each object specified as follows:<br>

<i>\**object_name<br>
material_id<br>
m </i>:M<br>
<i>n</i> :N<br>


U Knot Vector<br>
<i>u(1)<br>
...<br>
u(n+4)</i><br>

V Knot Vector<br>
<i>v(1)<br>
...<br>
v(m+4)</i><br>

Control Points<br>
<i>c(1,1)<br>
...<br>
c(1,n)<br>

<i>c(2,1)<br>
...<br>
c(2,n)<br>
...<br>
...<br>
c(m,1)<br>
...<br>
c(m,n)</i><br>

The <i>material_id</i> is a number from 0 to 34 that specifies the material. The ncat materials are as follows:<br>

<table>
<figcaption><b>Table 2: NCAT Materials</b></figcaption>
<tr><td><b>material_id</b></td>	<td><b>Material</b></td></tr>
<tr><td>0</td>	<td>ncat_water</td></tr>
<tr><td>1</td>	<td>ncat_muscle</td></tr>
<tr><td>2</td>	<td>	ncat_lung</td></tr>
<tr><td>3</td>	<td>	ncat_dry_spine</td></tr>
<tr><td>4</td>	<td>	ncat_dry_rib</td></tr>
<tr><td>5</td>	<td>	ncat_adipose</td></tr>
<tr><td>6</td>	<td>	ncat_blood</td></tr>
<tr><td>7</td>	<td>	ncat_heart</td></tr>
<tr><td>8</td>	<td>	ncat_kidney</td></tr>
<tr><td>9</td>	<td>	ncat_liver</td></tr>
<tr><td>10</td>	<td>	ncat_lymph</td></tr>
<tr><td>11</td>	<td>	ncat_pancreas</td></tr>
<tr><td>12</td>	<td>	ncat_intestine</td></tr>
<tr><td>13</td>	<td>	ncat_skull</td></tr>
<tr><td>14</td>	<td>	ncat_cartilage</td></tr>
<tr><td>15</td>	<td>	ncat_brain</td></tr>
<tr><td>16</td>	<td>	ncat_spleen</td></tr>
<tr><td>17</td>	<td>      ncat_iodine_blood</td></tr>
<tr><td>18</td>	<td>      ncat_iron</td></tr>
<tr><td>19</td>	<td>      ncat_pmma</td></tr>
<tr><td>20</td>	<td>      ncat_aluminum</td></tr>
<tr><td>21</td>	<td>      ncat_titanium</td></tr>
<tr><td>22 </td>	<td>     ncat_air</td></tr>
<tr><td>23</td>	<td>      ncat_graphite</td></tr>
<tr><td>24 </td>	<td>     ncat_lead</td></tr>
<tr><td>25 </td>	<td>     ncat_breast_mammary</td></tr>
<tr><td>26</td>	<td>      ncat_skin</td></tr>
<tr><td>27 </td>	<td>     ncat_iodine</td></tr>
<tr><td>28 </td>	<td>     ncat_eye_lens</td></tr>
<tr><td>29</td>	<td>      ncat_ovary</td></tr>
<tr><td>30 </td>	<td>     ncat_red_marrow</td></tr>
<tr><td>31 </td>	<td>     ncat_yellow_marrow</td></tr>
<tr><td>32</td>	<td>      ncat_testis</td></tr>
<tr><td>33 </td>	<td>     ncat_thyroid</td></tr>
<tr><td>34 </td>	<td>     ncat_bladder</td></tr>
</table>



