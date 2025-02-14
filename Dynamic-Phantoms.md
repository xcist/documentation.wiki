## Dynamic Phantoms                                  


CatSim now provides a very basic means of producing dynamic simulations. This is done by specifying a series of phantom files, each of which provides a snapshot of the phantom at a particular time. The filenames of these phantoms must all be identical except for the specification of the phase number. For example, if simulation of a phantom with 200 unique phases is desired, 200 different files would be needed. These could, for example, be named <code>my_dynamic_1.ppm, my_dynamic_2.ppm, my_dynamic_3.ppm, …, my_dynamic_200.ppm</code>. In the <code>.cfg</code> file, the phantom filename would be specified as <code>my_dynamic_&.ppm</code> in this case. Other changes to the config file might be as follows:<br>

```
cfg.dynamic_phantom = 1;
Nphases = 200;
bpm = 60;
cfg.phase_length = (60/bpm)*(ones(1,Nphases)/Nphases);
start_time=0;
% optional dynamic phantom parameters
% (do not specify one but not the other)
cfg.phase_start_time = start_time;
cfg.current_phase = 1;
```


Note that there are two required variables. The first is the <code>cfg.dynamic_phantom</code> flag, which must be set to 1. The other is <code>cfg.phase_length</code>, which is a vector that specifies the amount of time that the phantom is in each state. There are also two optional parameters (<code>cfg.phase_start_time</code> and <code>cfg.current_phase</code>) that allow one to specify a phase other than the first phase as the initial phase.<br>

There is a second means for specifying a dynamic phantom that requires only one filename.  To use this second dynamic phantom mode, you must set the following:<br>

```
cfg.dynamic_phantom = 2;
```

This second dynamic mode is only compatible with the <code>.ppm</code> format.  Each time the phantom is reloaded (i.e., you are in a new phase), the <code>.ppm</code> file is re-executed.  The mechanism for making the phantom different is that the <code>cfg</code> parameter time is available when the <code>.ppm</code> file is executed.  Thus, to make a sphere that moves in z sinusoidally at a rate of one period per second and an amplitude of 10 mm, you could do this:<br>

```
obj.center = [0 0 10*sin(cfg.time*2*pi)];
obj.type = ‘Ellipsoid’;
obj.half_axes = [50 50 50];
eval(update);
```

This assumes you are using the <code>.ppm</code> header specified in <code>example.ppm</code>

