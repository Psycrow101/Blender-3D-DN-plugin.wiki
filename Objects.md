There are 4 types of objects:
* Armature (Scene Root)
* Mesh
* Dummy
* Collision

The object type is determined by its class and the "Type" value in the **Object Properties** menu. Objects with an undefined type or with a value of "None" are not exported.

![1](https://github.com/user-attachments/assets/2b34a6be-2399-44fc-ba30-71a4fd116e49)

## Armature (Scene Root)
**Type**: Object [Armature]

The object is an armature, which is the parent of all other objects of other types. The model (`MSH`) can contain only one such object. You can create several armatures, but only the active one will be exported. The bounding box of the model is configured in the **Object Properties**.

![2](https://github.com/user-attachments/assets/6b53036d-26d6-4ad8-9c40-5f16bf561c83)

In `MSH` armature contains bones without hierarchy. Bone inheritance appears after animation import (`ANI`).

_NOTE: Armature child objects can only be first level nested, otherwise nested objects will be ignored during export._

## Mesh
**Type**: Object [Mesh]

Mesh object contains vertices, polygons, normals, UV and vertex groups of the model. The model (`MSH`) can contain several such objects. Each mesh should be assigned only 1 material, which can be exported to `SKN`. The mesh parent and the method for storing polygons (Triangle Strip or Triangle List) are configured in the **Object Properties**.

![3](https://github.com/user-attachments/assets/2b871378-a6c8-4674-bd0d-b44627dd5407)

## Dummy
**Type**: Object [Empty]

The object is a placeholder for effects in the game. The position of the object is relative to the position of the parent bone or Scene Root. When changing the "Parent" value in **Object Properties**, the parent bone will be set automatically.

![4](https://github.com/user-attachments/assets/75947bb1-b308-4dd1-99e9-1a9ee4a0d250)

_NOTE: Dummy rotation is only available in MSH since version 13._

## Collision
**Type**: Collision Object [Empty or Mesh]

The object is a collision primitive. There are 4 types:
* Box
* Sphere
* Capsule
* Mesh

![5](https://github.com/user-attachments/assets/4bc102bb-c471-45d8-88ec-9da141249ff7)

_NOTE: The collision object name is only available in MSH since version 11._

### Box Collision
Box collision is a regular primitive with 6 faces. It can be rotated and scaled.

### Sphere Collision
Sphere collision is a sphere-shaped primitive. It has only a center position and a radius determined by the scale of the object. Each scale axis must be the same and greater than zero.

### Capsule Collision
Capsule collision is a sphere-shaped primitive. Unlike a sphere, it has rotation and height. Scale.x and scale.y must be the same and greater than zero. Scale.z defines the height of the capsule and must be greater than zero.

### Mesh Collision
Mesh collision contains vertices and polygons, like a Mesh object. It is used to create complex-shaped collisions.
