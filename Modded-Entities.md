The mod only comes with support for Vanilla Minecraft mobs.  
All icons (vanilla and modded) can be overridden by resource packs.  
  
For modded entities you need to provide your own assets.    
This can be done by packaging the icons along with your mod.  
The icons need to be in the same namespace your entities are registered to.  

## Examples for the locations

The Vanilla pig with the id `minecraft:pig` has the mob category `creature`,  
so their icon is expected to be at `assets/minecraft/textures/entity_icon/creature/pig.png`.  
  
The kobold from The Twilight Forest with the id `twilightforest:kobold` has the mob category `monster`,  
so their icon is expected to be at `assets/twilightforest/textures/entity_icon/monster/kobold.png`.  

## Texture formats

> [!NOTE]
> Currently supported are only images with sizes of 16x16 pixels.  
> Transparent images are recommended.  
  
Usually the icons look best when the entity is portrayed form the front,  
like the cow <img src="https://minecraft.wiki/images/EntitySprite_cow.png" alt="cow image" width="20" height="20"/> 
or the pig <img src="https://minecraft.wiki/images/EntitySprite_pig.png" alt="cow image" width="20" height="20"/>.  
  
If you have them looking to a side, I suggest them to be looking to the left 
(like the horse <img src="https://i.ibb.co/s1g4HdY/Entity-Sprite-horse.png" alt="horse" width="20" height="20"/>) 
so they have a similar style with the vanilla mobs.