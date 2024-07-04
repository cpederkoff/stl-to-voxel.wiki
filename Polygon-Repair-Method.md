

# This Method
This method works by performing the following steps:

Calculate the angle from an endpoint which points in the direction of the target winding number level curve. 

![initialangle](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1117aad8-168d-4dda-9df3-19f7727cba7e)

Then construct a level curve vector field function.

![vector_field](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/256c7d51-2d1e-4927-a95b-c91367e589a8)
Using the initial direction, follow the vector field until an endpoint is reached.

![follow vec 2](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/69352f63-e76e-49e9-93c2-e2667ebab1b6)
This algorithm computes the connectivity between endpoints and can output the repaired polygon with no new points.
![repaired2](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1a5a0375-8d86-4cf6-bdc6-d0463d90081e)

### How the level curve vector field is computed

To compute the winding number at a given point for a single segment, subtract the angle of the two vectors which point at the start and end of the segment.

$$atan2(end-pt) - atan2(start-pt)$$

![angle](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/2cadf994-bc4f-4337-9b39-13389b865656)

Repeating this for all other line segments produces the total winding number at that point.
$$Winding\_Number(pt) = \sum_{start,end}^{segs} atan2(end-pt) - atan2(start-pt)$$

The gradient of the atan2 function is:
$$\nabla \text{atan2}=\left({-y\over x^2+y^2}, \ {x\over x^2+y^2}\right)$$
The level curve is the vector field in the direction of _least_ change and is orthogonal to the gradient. This can be written as:
$$level = \left({x\over x^2+y^2}, \ {y\over x^2+y^2}\right)$$ 

In this way we can compute the level curve vector field for all segments:
$$Level\_Curve(pt) =\sum_{start,end}^{segs}level(end-pt) - level(start-pt)$$

Following this vector field produces the same curve that is found in other methods, while requiring far less computation.
![overlayed](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1fa831ef-ddb8-4e08-adbf-e90f68dfcc5c)
### How the initial direction is computed
Using the formula for winding numbers, we compute the winding number for an endpoint of a segment. 
$$Winding\_Number(pt) = \sum_{start,end}^{segs} atan2(end-pt) - atan2(start-pt)$$
However, we leave the end angle as a variable, as it cannot be computed with atan2. 
$$Winding\_Number(pt)  = X - atan2(start-pt) + \sum_{start,end}^{other\_segs} atan2(end-pt) - atan2(start-pt) $$
Given we know what we want the winding number to be (generally pi radians) the expression can be written:
$$\pi  = X - atan2(start-pt) + \sum_{start,end}^{other\_segs} atan2(end-pt) - atan2(start-pt) $$

If we rearrange this it becomes:
$$-X =  - \pi - atan2(start-pt) + \sum_{start,end}^{other\_segs} atan2(end-pt) - atan2(start-pt) $$
Adding pi to both sides
$$\pi-X =  - atan2(start-pt) + \sum_{start,end}^{other\_segs} atan2(end-pt) - atan2(start-pt) $$
Which, due to angle identities becomes
$$X =  - atan2(start-pt) + \sum_{start,end}^{other\_segs} atan2(end-pt) - atan2(start-pt)$$
# Other Method
Graph the winding number at every pixel.

![arrows_winding](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/7180dcfa-8129-4f8b-8db7-30bbb1eec5b0)

Every pixel above a threshold is considered inside.

![winding_threshold](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/8827f7a7-3c82-4f11-97d1-c08b8f33ad14)

This is simpler conceptually, but computationally expensive to compute. It requires computation per-pixel, and produces rasterized output, not a connected polygon.
