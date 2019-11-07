Each scene consists in a list of 2D entities, such as walls, pillars, crates, characters, space ships, enemies, candles, torches or even floor tiles or back/foreground decorative elements.

Entities may be dynamically added to scene during gameplay through scripting (`AddEntity` function).

  *![][1] 
    
    The Entity Editor tab

Each entity may consist of:

![][2] **Sprite (diffuse map):**&nbsp;determines entity color and shape from a bitmap file. Transparent pixels are supported.  
  
  


![][3] **Normal map:**&nbsp;used for rich 3D lighting.&nbsp;This bitmap represents what the entity surface looks like. Entities without a normal map will look flat when lit.  
  


![][4] **Gloss map:**&nbsp;used for specular lighting.&nbsp;This bitmap will determine how parts of the sprite should reflect light sources. Brighter pixels increase reflection shininess.

![][5] **Particle system slot-A/0:**&nbsp;each entity may have up to two particle systems attached to it. Both may be used at the same time for creating effects such as fire (using particle slot A) and smoke (using slot B). If the particle system on slot A is not infinite (has no limited number of repetitions) and its owner entity has a light source, the light source brightness will decrease accordingly to how many particles are still alive.

![][6] **Particle system slot-B/1:**&nbsp;Second particle source.  
  
  
  


**Light source:**&nbsp;entities may cast a point light. Lights have individual customization properties such as color and range.

**Light halo bitmap:**&nbsp;if the entity has its own light source, it may have a bitmap to be rendered as a light halo (optional).

**Physics-simulated body:** a Box2D body can be assigned to entity in order to enable simulation. The collision shape may be a _box_, _circle_, a _polygon_ or a _compound shape_. [More about physics on Ethanon Engine][7].

Combinations of the elements listed above may create various sorts of entities:

![][8] 

![][9] 

Entity content:

  * Bitmap
  * normal map
  * Particle system A (the fire)
  * Particle system B (the smoke)
  * Light source
  * Halo

Entity content:

  * Bitmap
  * normal map

Entities are stored in *.ent files.

**Warning!** Shadows are not available on OpenGL ES 2.0 implementations (Android and iOS)

Once added into the scene, every single entity is assigned an identification number (ID number). Many entities in a scene will probably share several properties in common, e.g.: the same original file name, the same sprite file, etc. but never the same ID number.

Examples of entity usage in script:

    // add zombie to scene
    AddEntity("zombie.ent", vector3(posX, posY, posZ), angle);
    
    // add a character to scene, retrieve a handle and move him
    ETHEntity@ heroHandle;
    AddEntity("hero.ent", heroPos, @heroHandle);
    heroHandle.AddToPosition(movementVector);

 [1]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/entity-editor.png
 [2]: ../../app/webroot/img/barril.png
 [3]: ../../app/webroot/img/barril_nm.png
 [4]: ../../app/webroot/img/barril_gloss.png
 [5]: ../../app/webroot/img/particle_a.png
 [6]: ../../app/webroot/img/particle_b.png
 [7]: ../../manual/72
 [8]: ../../app/webroot/img/fire.png
 [9]: ../../app/webroot/img/pilar.png