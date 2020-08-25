cfg.sim.reCalcDet = 0
cfg.sim.reCalcSrc = 0
cfg.sim.reCalcRayAngle = 0
cfg.sim.reCalcSpec = 0
cfg.sim.reCalcFilt = 0
cfg.sim.reCalcFlux = 0
cfg.sim.reCalcPht = 0
cfg.sim.reCalcDet = 0
cfg.sim.reCalcDet = 0

cfg.sim.resultsBaseName = "VCT_test"
cfg.sim.dutyRatio = 1
cfg.sim.scanType = [1, 0, 0]  # flags for airscan, offset scan, phantom scan

cfg.callback.detector = "Detector_ThirdgenCurved"
cfg.callback.source = "Source_Uniform"
cfg.callback.ray_angle = "Detector_RayAngles_2D"
cfg.callback.spectrum = "Spectrum"
cfg.callback.filter = "Xray_Filter"
cfg.callback.flux = "Detection_Flux"
cfg.callback.phantom = "Phantom_Voxelized"
cfg.callback.gantry = "Gantry_Helical"
cfg.callback.projector = "C_Projector_Voxelized"
cfg.callback.scatter = ""
cfg.callback.detection = "Detection_EI"
cfg.callback.output = "WriteRawView"

cfg.callback.prefilter = "Detection_prefilter"
cfg.callback.crosstalk = ""
cfg.callback.lag = ""
cfg.callback.crosstalk_opt = ""
cfg.callback.DAS = "Detection_DAS"

cfg.phantom.filename = 'BIG.json'
cfg.phantom.positionOffset = [0, 0, 0]

cfg.detector.sid = 541
cfg.detector.sdd = 949
cfg.detector.rowsPerMod = 16
cfg.detector.colsPerMod = 16
cfg.detector.colOffset = -1.25
cfg.detector.rowOffset = 0
cfg.detector.colSize = 1.0239
cfg.detector.rowSize = 1.096349
cfg.detector.colFillFraction = 0.8
cfg.detector.rowFillFraction = 0.8
cfg.detector.colCount = 880
cfg.detector.rowCount = cfg.detector.rowsPerMod

cfg.detector.material = "lumex"
cfg.detector.depth = 2.8
# cfg.detector.prefilter = ['al', 0.1]

cfg.detection.eNoise = 0
cfg.detection.gain = 17.3691

cfg.source.targetAngle = 7
cfg.source.width = 1
cfg.source.length = 0.9
cfg.source.focalSpotOffset = [0, 0, 0];
cfg.source.flatFilter = ['al', 0.1, 'water', 2]

cfg.spectrum.filename = "tungsten_tar7_120_filt.dat"
cfg.spectrum.nEbin = 12
cfg.spectrum.scaleCorrectionFactor = 1
cfg.spectrum.monoEnergy = -1

cfg.protocol.mA = 200
cfg.protocol.viewsPerRotation = 984
cfg.protocol.totalViews = cfg.protocol.viewsPerRotation
cfg.protocol.startViewId = 0
cfg.protocol.stopViewId = cfg.protocol.startViewId+cfg.protocol.totalViews-1
cfg.protocol.airscanTotalViews = 1
cfg.protocol.offsetScanTotalViews = 1

cfg.protocol.rotationTime = 1
cfg.protocol.rotationDirection = 1
cfg.protocol.startAngle = 0		# deg
cfg.protocol.tableSpeed = 0
cfg.protocol.startZ = 0
cfg.protocol.tiltAngle = 0
cfg.protocol.wobbleDistance = 0

cfg.protocol.bowtie = 'medium'
cfg.protocol.enableQuantumNoise = 1

cfg.oversample.col = 2
cfg.oversample.row = 2
cfg.oversample.focalX = 2
cfg.oversample.focalY = 2
cfg.oversample.subViewNum = 2

cfg.recon.fov = 220
cfg.recon.size = 512
cfg.recon.plans= cfg.detector.rowCount
cfg.recon.sliceThickness = 0.625
cfg.recon.center = [0, 0, 0]

