



# Fast Winding Number Polygon Repair
This method works by performing two main steps:

Calculate the starting angle: 

![startingang](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/9ac4cac5-bfbe-46bd-84ac-41bee330642a)

Follow a vector field in the initial direction until an endpoint is reached.

![all2](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/c9dcf641-924e-4294-af70-92b5a29d2b34)

Following this vector field produces the same curve that is found in other methods, while requiring far less computation.

![overlayed](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1fa831ef-ddb8-4e08-adbf-e90f68dfcc5c)

This algorithm computes the connectivity between endpoints and can output the repaired polygon with no new points.

![repaired2](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/1a5a0375-8d86-4cf6-bdc6-d0463d90081e)

### Vector Field
The vector field used here is the level curve of the winding number. This is a function which, given a point, will output the direction of zero change in winding number.

The formula to compute the winding number for a single line segment is:

$$atan2({\color{blue}end-pt}) - atan2({\color{green}start-pt}) $$

![angle](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/2cadf994-bc4f-4337-9b39-13389b865656)

Repeating this for all other line segments produces the total winding number.
$$W(pt) = \sum_{start,end}^{segs} atan2(end-pt) - atan2(start-pt)$$
The gradient of the atan2 function is:
$$\nabla \text{atan2}=\left({-y\over x^2+y^2}, \ {x\over x^2+y^2}\right)$$
The level curve, which is the vector field in the direction of _least_ change, is orthogonal to the gradient. This can be written as:
$$level(x,y) =\left({x\over x^2+y^2}, \ {y\over x^2+y^2}\right)$$ 
Thus, the level curve for all segments is:
$$LevelCurve(pt) =\sum_{start,end}^{segs}level(end-pt) - level(start-pt)$$
In practice, only the ends of a polyline are used, as intermediate points cancel out.
### Initial Direction
Given the formula for calculating a winding number:
$$W(pt) = \sum_{start,end}^{segs} atan2(end-pt) - atan2(start-pt)$$
We compute the winding number for the end of a given segment. Here, the angle at end1 is left as an unknown angle.
$$W(end_1)  = \theta_{end} - atan2(start_1-end_1) + \sum_{start,end}^{OtherSegs} ... $$
In this case, the winding number is known, so the expression can be written:
$$w_{target}  = \theta_{end}  - atan2(start-pt) + \sum_{start,end}^{OtherSegs} ...$$
Solving for θ yields:
$$\theta_{end}  = \pi-w_{target} - atan2(start-pt) + \sum_{start,end}^{OtherSegs} ...$$
Generally, the target winding number is π, so this further simplifies to
$$\theta_{end}  = - atan2(start-pt) + \sum_{start,end}^{OtherSegs} ...$$
In summary, this formula yields the direction of the target winding number.

![startingang](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/9ac4cac5-bfbe-46bd-84ac-41bee330642a)

In practice, only the ends of a polyline are used, as intermediate points cancel out.
# Other Method
Graph the winding number at every pixel.

![arrows_winding](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/7180dcfa-8129-4f8b-8db7-30bbb1eec5b0)

Every pixel above a threshold is considered inside.

![winding_threshold](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/8827f7a7-3c82-4f11-97d1-c08b8f33ad14)

This is simpler conceptually, but computationally expensive to compute. It requires computation per-pixel, and produces rasterized output, not a connected polygon.
