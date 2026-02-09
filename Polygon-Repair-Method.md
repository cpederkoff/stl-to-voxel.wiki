# Previous Methods
Graph the winding number at every pixel. Every pixel above a threshold is considered inside.

![6](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/ea44f3f2-166f-40a4-af74-02b1c8fc2765)
![7](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/e4e6996f-2566-4958-abf4-82502e1bbdb6)

This is the process used in [this paper](https://dl.acm.org/doi/abs/10.1145/2461912.2461916)

This method is inefficient because:
* winding number is computed for every pixel
* winding number computation requires multiple atan2 calls


This method is non-ideal because:
* It produces a rasterized output instead of preserving the polygon format
* It is indirectly computing a path to close a polyline

# Fast Winding Number Polygon Repair
This method directly computes a path to connect the ends of polylines.
It does this by computing the level curve (a vector field of least change) of winding number values, computes an initial value, then numerically integrates. 
The method works with two main steps:

Calculate the vector field, calculate the starting angle, numerically integrate.

![vecfield](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/527b7f54-fcbf-48a8-88c8-ef5e9ff315cc)
![1](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/e443127d-c1c6-40d6-a1bd-3a0febe10e59)
![2](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/65f48b61-0dcc-4587-8659-14489e20372d)

Following this vector field produces the same curve that is found in previous methods, while requiring far less computation. (Yellow: previous pixel winding number threshold method. Blue: this method)
Accuracy can be improved by using a smaller step size or more sophisticated numerical integration methods like [RK4](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods).

![3](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/7dc78f49-3c17-4221-af58-2ff8286142d7)

Additionally, because this algorithm operates on polygons, it computes the connectivity between endpoints and can therefore output a repaired polygon with no new points.

![4](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/7d265286-fdd5-42bd-bf9f-a7d57595674c)

## Computing the Vector Field
The vector field used in this algorithm is a function which, given a point, will output the direction of zero change in winding number. 

The formula to compute the winding number for a single line segment is:

$$\theta = atan2({\color{green}end-pt}) - atan2({\color{blue}start-pt}) $$

![5](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/41cf21fb-79b7-496a-8eca-00046e2e8af8)

Repeating this for all other line segments produces the total winding number.

$$W(pt) = \sum_{start,end}^{segs} atan2(end-pt) - atan2(start-pt)$$

The gradient of the atan2 function is:

$$\nabla \text{atan2}=\left({-y\over x^2+y^2}, \ {x\over x^2+y^2}\right)$$

![grad](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/3c915bad-76c1-4675-ab0e-d8e542e935f6)

The level curve, which is the vector field in the direction of _least_ change, is orthogonal to the gradient. This can be written as:

$$level(x,y) =\left({x\over x^2+y^2}, \ {y\over x^2+y^2}\right)$$ 

![level1](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/12323737-f122-479f-bad0-dc29d7c9e6fb)

The level curve for all segments is:

$$LevelCurve(pt) =\sum_{start,end}^{segs}level(end-pt) - level(start-pt)$$

![vecfield](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/527b7f54-fcbf-48a8-88c8-ef5e9ff315cc)

In practice, only the ends of a polyline are used, as intermediate points cancel out.
## Initial Direction
We would like to compute the initial direction from an endpoint to start numerical integration. To do this we set a target winding number of $$\pi$$. We also want to solve for the point $$end_1$$ 

Given the formula for calculating a winding number we first set it to our target of $$\pi$$:

$$\pi = \sum_{start,end}^{segs} atan2(end-pt) - atan2(start-pt)$$

We compute the winding number for the end of a given segment. Here, the angle at end1 is left as an unknown angle.

$$\pi = \theta_{end} - atan2(start_1-end_1) + \sum_{start,end}^{OtherSegs} ... $$

In this case, the winding number is known, so the expression can be written:

$$\pi  = \theta_{end} - atan2(start_1-end_1) + \sum_{start,end}^{OtherSegs} ...$$

Solving for θ yields:

$$\theta_{end}  = \pi-w_{target} - atan2(start-pt) + \sum_{start,end}^{OtherSegs} ...$$

Generally, the target winding number is π, so this further simplifies to

$$\theta_{end}  = - atan2(start-pt) + \sum_{start,end}^{OtherSegs} ...$$

In summary, this formula yields the direction of the target winding number.

![1](https://github.com/cpederkoff/stl-to-voxel/assets/6548797/7782dadc-9514-4f7b-834e-6630f564d571)

Additionally, because the output required is (Δx, Δy) and not θ, by exploiting [atan2 identities](https://en.wikipedia.org/wiki/Atan2#Angle_sum_and_difference_identity) the output can be computed without any calls to atan2.

Varying the target winding number changes the path through the vector field

<kbd>
  <img src="https://github.com/cpederkoff/stl-to-voxel/assets/6548797/28c4113e-0a3d-461c-9544-e18d37977eb3">
</kbd>

In practice, only the ends of a polyline are used, as intermediate points cancel out.
