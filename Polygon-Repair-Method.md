
# Polygon Repair

## This method
### Overview
Calculate the angle from an endpoint which points in the initial direction. This is the direction of the winding number threshold curve

![initialangle](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1117aad8-168d-4dda-9df3-19f7727cba7e)

Then construct a vector field function of equal winding numbers.

![vector_field](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/256c7d51-2d1e-4927-a95b-c91367e589a8)

Follow the vector field starting from the initial direction until an endpoint is reached.

![winding2](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/b4f2a50f-1968-49bd-a1e0-70cc0175a81e)

### How to compute the vector field
To compute the winding number at a given point for a single segment, we subtract the angle of the two vectors which point at the start and end of the segment

$$atan2(v_{start}) - atan2(v_{end})$$

![angle](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/2cadf994-bc4f-4337-9b39-13389b865656)

The process is repeated for all other line segments and the results are added together.
$$\sum_{start,end}^{segs} atan2(v_{start}) - atan2(v_{end})$$

The gradient of the atan2 function is 
$$\nabla \text{atan2}=\left({-y\over x^2+y^2}, \ {x\over x^2+y^2}\right)$$
The level curve is the vector field in the direction of _least_ change and is orthogonal to the gradient. This can be written as 
$$level = \left({x\over x^2+y^2}, \ {y\over x^2+y^2}\right)$$ 

In this way we can compute the complete vector field of least change for all segments:
$$\sum_{start,end}^{segs}level(v_{start}) - level(v_{end})$$

Following this vector field finds the same curve that is found in other methods, while requiring far less computation.
![overlayed](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1fa831ef-ddb8-4e08-adbf-e90f68dfcc5c)

## Other methods:

Start with a list of line segments which do not form a complete polygon:

![incomplete_polygon](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/494136af-041b-4d80-9e93-eb608ed0611b)

Graph the winding number at every pixel

![arrows_winding](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/7180dcfa-8129-4f8b-8db7-30bbb1eec5b0)

Every pixel above a threshold is considered inside.

![winding_threshold](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/8827f7a7-3c82-4f11-97d1-c08b8f33ad14)

This is computationally expensive to compute. It requires computation per-pixel, and produces rasterized output, not a connected polygon.
