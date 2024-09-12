Texture Atlasing is a tool section that allows for generating a list of materials and then merging them into an atlas

To start, click the "Reload Texture Atlas Material List" And it will generate a list of materials in the scene.
Then, for each material, select the image (if the material has one for that type) for each atlas type.
For example, Albedo would be your color, while Normal will be the blue image that makes your model have detail

Then, hitting "Atlas Materials" will atlas the images for each material and combine it into one large image. 
Any materials that don't specify an image for any atlas (like if a material doesn't have a normal map) will have the space filled by a solid color that will make the material look the same as before. If one or more of the images for a material is bigger than the rest, then the rest of the images are scaled up to fit the largest image, preventing mismatched Atlas regions.