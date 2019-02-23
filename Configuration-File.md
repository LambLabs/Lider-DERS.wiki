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

Lider-DERS uses `OutputCameraName<N>` parameter to indicated which depth maps to estimated based on all InputCamera 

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

## Input parameters

Input parameters section specifies 
* `FileInputViewImage0` .. `FileInputViewImage<N>` \
   Path and filename (with the .yuv) to the 0, 1 up to N-th video sequence to be used for depth estimation.

Example input parameter section of the configuration file

    #=============== INPUT PARAMETERS ================

    FileInputViewImage0     ..\TextureContent\v6_1920x1080_8bps_YUV420.yuv
    FileInputViewImage1     ..\TextureContent\v7_1920x1080_8bps_YUV420.yuv
    FileInputViewImage2     ..\TextureContent\v8_1920x1080_8bps_YUV420.yuv
    FileInputViewImage3     ..\TextureContent\v5_1920x1080_8bps_YUV420.yuv
    FileInputViewImage4     ..\TextureContent\v9_1920x1080_8bps_YUV420.yuv

## Output parameters

Outp parameters section specifies 
* `FileOutputDepthMapImage0` .. `FileOutputDepthMapImage<N>` \
   Path and filename (with the .yuv) to the 0, 1 up to N-th depth map sequence to be used for store estimated depth map.

Example outpur parameter section of the configuration file

    #=============== OUTPUT PARAMETERS ================
    
    FileOutputDepthMapImage0 v7_1920x1080_0_3_1_62d_16bps_cf400.yuv
    FileOutputDepthMapImage1 v6_1920x1080_0_3_1_62d_16bps_cf400.yuv
    FileOutputDepthMapImage2 v8_1920x1080_0_3_1_62d_16bps_cf400.yuv

