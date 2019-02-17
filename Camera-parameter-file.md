Camera parameters file constans of intrinsic and extrinsig camera matricess of a pin hole camera model. 
Camera parameters shall be specified as rotation matrix R, translation vector t, intrinsic matrix A for each camera i. Values shall be given in floating point precision as accurate as possible. 

The extrinsic camera parameters R and t shall be specified according to a right-handed coordinate system. The upper left corner of an image shall be the origin for corresponding image/camera coordinates, i.e., the (0,0) coordinate, with all other corners of the image having non-negative coordinates. 

The rotation matrix R(i) for i-th camera is represented as follows. 

|---------|---------|---------|
| r_11(i) | r_12(i) | r_13(i) |
|---------|---------|---------|
| r_21(i) | r_22(i) | r_23(i) |
|---------|---------|---------|
| r_31(i) | r_32(i) | r_33(i) |
|---------|---------|---------|

Examplary camera parameter file

    param_v0
    1546.738242 0.000000 980.168232
    0.000000 1547.755165 534.722224
    0.000000 0.000000 1.000000
    0.000000 0.000000
    1.000000 0.000000 0.000000 -0.2571709
    0.000000 1.000000 0.000000 0.000533212
    0.000000 0.000000 1.000000 -0.005623985

    param_v1
    1546.738242 0.000000 980.168232
    0.000000 1547.755165 534.722224
    0.000000 0.000000 1.000000
    0.000000 0.000000
    1.000000 0.000000 0.000000 -0.2204776
    0.000000 1.000000 0.000000 0.000295185
    0.000000 0.000000 1.000000 -0.004842245

    param_v2
    1546.738242 0.000000 980.168232
    0.000000 1547.755165 534.722224
    0.000000 0.000000 1.000000
    0.000000 0.000000
    1.000000 0.000000 0.000000 -0.1835734
    0.000000 1.000000 0.000000 0.000258404
    0.000000 0.000000 1.000000 -0.004245866

    param_v3
    1546.738242 0.000000 980.168232
    0.000000 1547.755165 534.722224
    0.000000 0.000000 1.000000
    0.000000 0.000000
    1.000000 0.000000 0.000000 -0.1470031
    0.000000 1.000000 0.000000 0.000164337
    0.000000 0.000000 1.000000 -0.003392388

