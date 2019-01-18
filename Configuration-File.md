## General Parameters

General section specifies 
* `SourceWidth` and `SourceHeight` \
   Resolution of the input videos in pixels
* `StratFrame` \
   Frame from which depth estimation will be start
* `TotalNumberOfFrames` \
   Specifies how many frames should be processed and how many depth maps frames will be estimated
* `FileCameraParameter`\
   Path and filename of the [[camera parameter file|camera parameter file]].


Example general section of the configuration file

    #=============== GENERAL PARAMETERS ================
    SourceWidth            1920
    SourceHeight           1080
    
    StartFrame             160
    TotalNumberOfFrames    1
    
    FileCameraParameter    Calib_Param_Kermit.txt
    
    DepthType              0 		# 0...from camera, 1...from world origin