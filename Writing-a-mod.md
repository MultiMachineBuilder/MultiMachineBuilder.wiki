This tutorial explains how to write a mod.

# Step 1: Environment set-up
1. Download the latest game directory from the releases section
2. Create a new project
3. Add the game JAR to IDE dependencies

# Step 2: The central
1. Create a class that implements AddonCentral with superclass constructors
2. In `info()` function, return an ModMetadata object with following information:
 * release date
 * author
 * description
 * name
3. Implement `firstOpen()` for any set-up commands
4. Implement `makeContent()` to create blocks and items
5. Implement `integrationModules()` to add any mod compatibility and recipes

# Step 3: The content
1. You can use any public method from the game in your mod(except for `public static void main(String[] args)` methods)
2. Draw some textures
3. Add blocks:
 * 0.3 and 0.2: `mmb.WORLD.tileworld.block.Block` and `mmb.WORLD.DrawerTexture`
 * 0.4 : `mmb.WORLD.block.BlockType` and `mmb.WORLD.BlockDrawer`'s `ofColor()` and `ofImage()`
 * 0.5 : `mmb.world.block.BlockType` and `mmb.graphics.texture.BlockDrawer`
4. Feel free to add your wildest imagination to your content. But don't create anything which is shocking, disturbing, violent, or sexual.