CatSim is written in Python and C-code. <br>

The intersection lengths <i>liso</i> are computed in the projector. This is CatSim’s engine and it is written in C-code for efficiency. In the case of analytic objects, all object intersections for a given line are sorted and the incremental path lengths are computed. For voxelized objects, path lengths are computed using the Distance Driven Projector. The Monte Carlo scatter and dose simulations also support voxelized objects. <br>

The CT architecture, physics and acquisition are written in Python. The design is highly modular, so that – for example – different detector models can be readily applied to the spectrum present at the surface of the detector. In particular, CatSim uses the notion of "callbacks", which are user-provided scripts that can be inserted into the processing chain. These callbacks allow CatSim to simulate any acquisition geometry of interest, as well as to model any focal spots, detector geometries, etc.<br>

The two levels (Python and C-code) are talking to each other through a clearly defined interface, which makes it straightforward to plug in new phantom types and the corresponding projector. 
