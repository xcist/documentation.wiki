The simulation is defined in a Python script, which is the input to the executable or a Python file.

Step 1: Define parameters that are specified in configuration files.
```

cfg = source_cfg("../xcist/cfg/default.cfg") # Set all parameters to default values.

cfg = source_cfg("../xcist/cfg/VCT.cfg")     # Over-ride some defaults to specify a VCT system.
```
You can change parameters here:
```
cfg.protocol.mA = 200
cfg.protocol.enableQuantumNoise = 1
```

Step 2: Define the scan approaches
You can run a complete scan simulation, i.e. calibration and phantom scans, using the following script:
```
ct = xc.CatSim(cfg)
```
You can run a single scan step, such as calibration scans:
```
ct = xc.CatSim()
ct.air_scan(cfg)
ct.offset_scan(cfg)
```