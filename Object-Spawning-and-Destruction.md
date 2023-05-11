To enable object spawning and destruction during runtime, you must set the spawn_and_destroy_objects_rate parameter in the [config file](https://github.com/HoangGiang93/mujoco_sim/wiki/1.-Launch-a-robot#2-customize-the-ros-parameters) to a value greater than zero. This parameter determines the rate at which the spawning and destruction operations occur. When these operations are triggered, mujoco_sim requires a short amount of time (below a millisecond) to load the new scene with the updated objects and their current states. It is important to note that if there are numerous requests simultaneously, it may significantly slow down the software. Additionally, when a spawning and destruction request is received for the same object at the same time, it is more efficient to perform no action. Therefore, it is beneficial to merge multiple requests and process them at a certain rate for optimal performance.

# Object Spawning

Spawning an object can be done either as a primitive shape (such as a cube, sphere, or cylinder), a mesh or a custom object. It is highly recommended to spawn objects as primitives whenever possible, as primitives tend to exhibit better collision and friction behavior compared to custom meshes.

To spawn an object, you can use the following ROS service call:

```
rosservice call /mujoco/spawn_objects "objects:
- info:
    name: ''
    type: 0
    movable: false
    size: {x: 0.0, y: 0.0, z: 0.0}
    rgba: {r: 0.0, g: 0.0, b: 0.0, a: 0.0}
    inertial:
      m: 0.0
      com: {x: 0.0, y: 0.0, z: 0.0}
      ixx: 0.0
      ixy: 0.0
      ixz: 0.0
      iyy: 0.0
      iyz: 0.0
      izz: 0.0
    mesh: ''
  pose:
    position: {x: 0.0, y: 0.0, z: 0.0}
    orientation: {x: 0.0, y: 0.0, z: 0.0, w: 0.0}
  velocity:
    linear: {x: 0.0, y: 0.0, z: 0.0}
    angular: {x: 0.0, y: 0.0, z: 0.0}"
```

It is important to ensure that the `size` and `rgba` parameters are set correctly when spawning an object. Each element of the `size` parameter should be greater than zero, and the `a` value in the `rgba` parameter must also be greater than zero. Failure to set these parameters correctly may result in the spawned object not being visible.

The `SpawnObject` request is an array, allowing you to spawn multiple objects simultaneously with a single call. The `SpawnObject` response is an array that contains the names of the objects that have been successfully spawned.

## Spawn an object as a primitive shape

When the parameter type is set to 0, 1, or 2, it allows you to specify the object as a Cube, Sphere, or Cylinder, respectively. In such cases, the mesh parameter will be disregarded as the object will be represented by the corresponding primitive shape.

## Spawn an object as a mesh

When the parameter type is set to 3, the mesh for the object will be determined by the value provided in the mesh parameter within the request. The mesh parameter should specify the path to the mesh file, which can be either a relative path or an absolute path.

For relative paths, if the path does not begin with a slash (/), it will be relative to the location from where the request is made. In the case of running a ROS node from a Python script, the relative path can be set based on the location of the Python script itself.

Currently, MuJoCo only supports objects in STL (Stereolithography) or OBJ (Wavefront OBJ) formats.

## Spawn an object as a custom object

A custom object, whether it is a rigid body or a rigid multi-body object, must be written in MJCF (MuJoCo XML Configuration) format. The file should have the .xml extension to be recognized by mujoco_sim.

# Object Destruction

Every object has a name, to request the destruction of an object, you can use the following call, providing the name of the object that needs to be destroyed:
```
rosservice call /mujoco/destroy_objects "names:
- ''"
```

The response of the object destruction service call provides the object state of the object at the moment it is destroyed. This can facilitate the transition between different physics engines when an object is destroyed in one world and subsequently spawned in another world.

# Examples:
In the `script` directory, you can find various tests related to object spawning and destruction. Here is an example of such a test:

```
roslaunch mujoco_sim mujoco_sim.launch
rosrun mujoco_sim test_spawn_and_destroy.py
```

[Example](https://github.com/HoangGiang93/mujoco_sim/assets/64316740/3872b289-7291-4b26-9ea9-d6911aed68e9)

