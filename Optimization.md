Optimization is a section for tools that will help make your model more performant in your target platform.

##Combine Materials
Combine Materials is a tool that combines materials with similar setups and textures, which helps with draw calls and material slot count.

## Merge Doubles Safely
Removes duplicate vertices while preserving important features like mouth shapes.
Is a quick solution but does not merge vertices that move at all. This is because moving vertices with this simple method are hard to decipher on if they should merge with other vertices close by or if they move away. For example a mouth that opens shouldn't be fused closed.

## Merge Doubles Safely Advanced
**Keep in mind, this option may take longer to calculate before finishing.**
**Being the superior option**, this will perfectly respect ShapeKeys. Even if a shapekey moves a set of vertices, this will merge the doubles on said vertices but not damage or disrupt the function of any shapekey. For example, it will not seal the lips of the mouth closed, but will fix split polygons that make up the lips. 

## Join All Meshes
Joins all the meshes on the targeted armature together, averages islands scale, and does all of this live without freezing the viewport (much)

## Join Selected Meshes
Joins selected meshes on the targeted armature together, averages islands scale, and does all of this live without freezing the viewport (much)