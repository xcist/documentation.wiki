The simulation is defined in a Python script, which is the primary input to CatSim, whether running the executable or running from within Python.
Sample scripts are included in the release; users can revise to create their own.
The script should contain the following elements.

**Step 1:** Define parameters that are specified in configuration files distributed with CatSim. These are assigned to the "cfg" variable.

```
cfg = source_cfg("../xcist/cfg/default.cfg") # Set all parameters to default values.
cfg = source_cfg("../xcist/cfg/VCT.cfg")     # Over-ride some defaults to specify a VCT system.
```
**Step 2:** Per user requirements, over-ride selected predefined parameters directly from within the script. For example,

```
cfg.protocol.mA = 200
cfg.protocol.enableQuantumNoise = 1
```

**Step 3:** Run the desired scans, and assign the result to a variable (in these examples, named "ct").

You can run a complete scan simulation, i.e. calibration and phantom scans, using the following command:
```
ct = xc.CatSim(cfg)
```

Or, you can run single scan steps, such as calibration scans:
```
ct = xc.CatSim()
ct.air_scan(cfg)
ct.offset_scan(cfg)
```