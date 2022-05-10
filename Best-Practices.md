## Femoral Implant Cost Function Stack
1. To start, you will always optimize the femoral implant first. This is due to (most of the time) the non-symmetric nature of the femoral implant and the ease with which the optimizer will find the local minimum of this implant. 
2. The best cost function for this is the `DIRECT_DILATION` cost function.

> Trunk. *xt=yt=zt=50, xr=yr=zr=45. Dilation=6, Stage Budget = 15000

> Branch xt=yt=zt=35, xr=yr=zr=30. Dilation = 3, Stage Budget = 15000, Branch Count = 2

> Leaf xt=yt=50, zt = 250, xr=yr=zr=3. Dilation = 1, Stage Budget = 10000

## Tibial Cost Function Stack
1. The tibia will always be optimized after the femur (because we use the position of the femur to optimize the location of the tibia. 
2. The best cost function for this is `DD_NEW_POLE_CONSTRANT`. This cost function is the contour-based DIRECT algorithm with an additional mediolateral penalty to encourage anatomically feasible ML translations between the two implants.
3. In order for this cost function to work, you have to choose `Multiple` in the model selection box, and make sure that you select the femur AFTER the tibia. In practice, this means that the tibia should be orange and the femur should be blue.
4. The search range, dilation parameters, and budget will be exactly the same as the femoral stack. The only additional piece is the `PoleWeight` parameter. Set this to 75 for each of the optimizer stages.

*note. xt/yt/zt = x-translation,etc/ xr/yr/zr = x-rotation,etc