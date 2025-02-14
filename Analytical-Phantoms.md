## Analytic File Format
<img align="right" width="20%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Section_18.2.png">

CatSim was originally developed to simulate the following analytic objects: cylinders, ellipsoids, boxes, and clipping planes. Subsequently, the capability to simulate other analytic objects has been added including hyperboloids of one plane, hyperboloids of two planes, cones, and tori (see figure to the right). However, the FORBILD phantom model does not support all these objects. For this and other reasons, we developed a new phantom format that’s based on Matlab syntax. We use the extension <code>.ppm</code> for the new (Matlab-based) format.

This syntax supports phantom files that contain <b>one</b> of two classes of shapes: analytic and polygonal.<br>

For analytic phantoms, use <code>cfg.callback_projector = 'C_Projector_Analytic';</code><br>

For polygonal phantoms, use <code>cfg.callback_projector = 'C_Projector_Polygon';</code><br>

Files in the .ppm file syntax are read in by executing them as Matlab scripts. At the end of execution, it is expected that each object in the phantom will be stored in a structure called <code>object</code>, and a list of the materials will be stored in a cell array called <code>materialList</code>. The object structure contains various fields as described below.<br>

<u>These fields are relevant to analytic and polygonal phantoms</u>:<br>

<table>
<tr>
<td><code>object.material</code></td>
<td>filename that describes the material or an index into the <code>materialList</code> (for example, if the <code>materialList</code> contains <code>‘water’</code>, and <code>‘bone’</code>, one could use the number 2 instead of the string <code>‘bone’</code>.</td>
</tr>

<tr>
<td><code>object.density</code></td>
<td>A density relative to the default density of the material.</td>

</table>

<u>These fields are relevant only to polygonal phantoms</u>:<br>

<table>
<tr>
<td><code>object.vertices</code></td>
<td>The vertices of the polygon</td>
</tr>

<tr>
<td><code>object.tri_inds</code></td>
<td>The indices of the vertices of each triangular face.  Faces with more than three vertices should be subdivided into triangles.</td>
</tr>
</table>


<u>These fields are relevant only to analytic phantoms</u>:

<table>
<tr>
<td><code>object.center</code></td>
<td>The center of the object</td>
</tr>

<tr>
<td><code>object.half_axes</code></td>
<td>The size of the object along 3 object axes</td>
</tr>

<tr>
<td><code>object.euler_angs</code></td>
<td>Three rotation angles that are applied sequentially (about z, y, and z axes respectively) in order to rotate the object to the desired orientation</td>
</tr>

<tr>
<td><code>object.type</code></td>
<td>can be any of the following: <code>Ellipsoid, Cylinder, Torus, Cone, Hyperboloid2, Hyperboloid1, VesselSeg, Box</code></td>
</tr>

<tr>
<td><code>object.axial_lims</code></td>
<td>Simple way to establish two basic clipping planes for cones and hyperboloids</td>
</tr>

<tr>
<td><code>object.shape</code></td>
<td>Used only for the torus object to define the thickness relative to the radius of curvature</td>
</tr>

<tr>
<td><code>object.clip</code></td>
<td>A set of clipping planes specified as a vector and a distance</td>
</tr>

<tr>
<td><code>object.name</code></td>
<td>object name (optional... used in PhantaSee)</td>
</tr>

<tr>
<td><code>object.color</code></rd>
<td>optional... used only in PhantaSee</td>
</tr>

<tr>
<td><code>object.group</code></td>
<td>optional... used only in PhantaSee</td>
</tr>

<tr>
<td><code>object.transparency</code></td>
<td>optional... used only in PhantaSee</td>
</tr>

</table>

There are many ways to structure the phantom description file since it is executed within Matlab. The most straightforward (and verbose) way to specify a given object is to set each parameter of each object on a separate line. For example:<br>

```
object{1}.center = [0.000000 0.000000 0.000000];
object{1}.half_axes = [108.000000 108.000000 17.500000];
object{1}.euler_angs = [0.000000 0.000000 0.000000];
object{1}.density = 1.000000;
object{1}.type = 'Cylinder';
object{1}.material = 'water';
object{1}.axial_lims = [0.000000 0.000000];
object{1}.shape = 0.000000;
object{1}.clip = [];
object{1}.color = [1.000000 0.000000 0.000000];
object{1}.group = 0;
object{1}.transparancy = 0.000000;   
```
<br>
Note that this can be problematic if you have a phantom of 100 objects and you want to add an object at the beginning of the list such that the former object 1 becomes object 2, the former object 2 becomes object 3 and so on. It is better, therefore, to use the function <code>AddObject()</code> to add the objects into the phantom as in the example <code>.ppm</code> file. Note also that most parameters have default values (the half_axes parameter does not), so there is no need to specify a parameter if you are happy with the default. There is a default header for <code>.ppm</code> files as follows:<br>
<br>

```
obj=[];object=[];
update = '[obj,object]=AddObject(obj,object,materialList);'
```

If this header is included, you can specify an object in a variable called obj and then evaluate the update step to add it to the phantom (which is stored in object).<br>

Furthermore, loops can be used to add many objects (e.g. resolution bars) with a small amount of code.<br>

