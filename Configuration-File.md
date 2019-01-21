Configuration file is composed of several sections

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

## Camera Configuration

Camea configuration section specifies 
* `NumberOfInputViews` \
   Number of input views used for depth estimation
* `NumberOfOutputDepths` \
   Number of output depth maps to be estimated based on input views
* `InputCameraName0` .. `InputCameraName<N>` \
   Camera parameter name associated with view input file 0,1 up to N from those specified in used [[camera parameter file|camera parameter file]] 
* `OutputCameraName0` .. `OutputCameraName<N>` \
   Camera parameter name associated with view depth map to be estimated from those specified in used [[camera parameter file|camera parameter file]]

Lider-DERS uses `OutputCameraName<N>` parameter to indicated with depth maps to estimated based on all InputCamera 

Example camera configuration section of the configuration file

    #=============== CAMERA CONFIGURATION ================ 

    NumberOfInputViews    3
    NumberOfOutputDepths  3

    InputCameraName0      param_v6
    InputCameraName1      param_v7
    InputCameraName2      param_v8
    InputCameraName3      param_v5
    InputCameraName4      param_v9

    OutputCameraName0     param_v7
    OutputCameraName1     param_v6
    OutputCameraName2     param_v8

