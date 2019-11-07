Start with Ethanon by making the "hello world" program of game development: _that_ great Moving-spaceship demo.

[![][1]][1]

## How it works create entities, script them, and go!

Game development process with Ethanon Engine follows four basic steps:

  1. Create your game entities (such as spaceships, asteroids and characters)
  2. Place your entities into a game scene
  3. Define each entity's behavior with scripting code
  4. Run your game!

Here's a step-by-step beginners guide.

## Installing Ethanon setup ethanon tools

### Windows

Download the [Windows SDK][2] and install it. Make sure you're running as system administrator.

The install wizard copies **Ethanon Editor**, which is used to create and edit game entities, scenes and particle effects. It also comes with&nbsp;**Ethanon Script Editor** (SciTE), the free text editor used to write game scripts.

### Mac OS X

Download the [Mac OS X SDK][2] and copy both _Ethanon Editor.app_ and _machine.app_ to your `/Applications` directory. You will need Sublime Text in order to run your game directly from the script editor (Sublime Text Plugin installation instructions inside the downloadable package).

In order to distribute your game for Mac OS X simply make a copy of _machine.app_ and rename it as you wish, then move all your game content into the `name-of-your-game.app/Contents/Resources/assets` folder. You can also customize your app icon by changing the&nbsp;`name-of-your-game.app/Contents/Resources/icon.icns` file.

### Sublime plug-in alternative (and better) code editor

In case you are not on Windows, or the current free Ethanon Script Editor (SciTE) is simply not good enough for you, you can always use the awesome [Sublime Text][3] for syntax highlighting and Build shortcuts. You can get the Ethanon plug-in for Sublime from our **[downloads section][2]**, instructions are included in the downloadable package.

After the plug-in is installed, in order to enable it for Building and Running Ethanon source files, open any `*.angelscript` file (like the `main.angelscript`) with Sublime Text, click `Tools` > `Build System` > `Ethanon`. As shown below:

[![][4]][4]

## The basics project and scene setup

  *  [![][5]][5] 
    
    Open the **Ethanon Editor**, click `File` and `New project...`

  *  [![][6]][6] 
    
    Create a new folder for our new project, give it a name and save the `.ethproj` file

  *  [![][7]][7] 
    
    Enter the `Entity editor` tab

  *  [![][8]][8] 
    
    Copy the [spaceship.png][9] file into the `/ee-hello-world/entities/` directory.
    
    Click `Add resources` and select `Add entity bitmap`

  *  [![][10]][10] 
    
    Choose your `spaceship.png` file

  *  [![][11]][11] 
    
    If everything went right, you will see the space ship sprite in the origin

  *  [![][12]][12] 
    
    Save the entity as `spaceship.ent`. Make sure you save it in the folder `/ee-hello-world/entities/`

  *  [![][13]][13] 
    
    1. Now let's open the `Scene editor` tab
    
    2. Move the cursor to the bottom of the window and click the `spaceship.ent` thumbnail to select it

  *  [![][14]][14] 
    
    Add one spaceship to scene by clicking where you want to put it

  *  [![][15]][15] 
    
    Click `File`, choose `Save` and save our scene as `scenes/first_scene.esc`

## The script control spaceship with arrow keys

It's code time! Open your `/ee-hello-world/main.angelscript` file with **Ethanon Script Editor** (SciTE), or [**Sublime Text**][3], this is where all your scripts start.

The lines of code below will use [entity callbacks][16] to move our spaceship entity with keyboard's arrow keys.

    void main()
    {
    	LoadScene("scenes/first_scene.esc");
    }
    
    // the function name must match the entity file name (spaceship.ent -> ETHCallback_spaceship)
    void ETHCallback_spaceship(ETHEntity@ thisEntity)
    {
    	ETHInput@ input = GetInputHandle();
    
    	if (input.KeyDown(K_RIGHT))
    		thisEntity.AddToPositionXY(vector2(2.0f, 0.0f));
    
    	if (input.KeyDown(K_LEFT))
    		thisEntity.AddToPositionXY(vector2(-2.0f, 0.0f));
    
    	if (input.KeyDown(K_UP))
    		thisEntity.AddToPositionXY(vector2(0.0f,-2.0f));
    
    	if (input.KeyDown(K_DOWN))
    		thisEntity.AddToPositionXY(vector2(0.0f, 2.0f));
    }

Learn more:

  * [Entity callbacks][16]
  * [ETHEntity object][17]
  * [ETHInput object][18]

Try adding more entities, changing movement speed or anything your imagination comes up with!

## Tutorials step-by-step guide

More examples in the [ethanon-samples repository at GitHub][19]:

  *  [![][20]][21] 
  *  [![][22]][23] 
  *  [![][24]][25] 
  *  [![][26]][27] 
  *  [![][28]][29]

 [1]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/00.x.png
 [2]: http://ethanonengine.com/downloads/
 [3]: http://www.sublimetext.com/
 [4]: https://dl.dropboxusercontent.com/u/42072982/ethanon_share/gfx/sublime-plugin-enable.png
 [5]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/01.0.png
 [6]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/02.0.png
 [7]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/03.0.png
 [8]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/04.0.png
 [9]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/spaceship.png
 [10]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/05.0.png
 [11]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/06.0.png
 [12]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/07.0.png
 [13]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/08.0.png
 [14]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/09.0.png
 [15]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/quick-start-guide/10.0.png
 [16]: ../../manual/32
 [17]: ../../api/class/9
 [18]: ../../api/class/10
 [19]: https://github.com/asantee/ethanon-samples
 [20]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/samples/01-moving-spaceship.png
 [21]: https://github.com/asantee/ethanon-samples/tree/master/quick-start/01-moving-spaceship
 [22]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/samples/02-shooting-spaceship.png
 [23]: https://github.com/asantee/ethanon-samples/tree/master/quick-start/02-shooting-spaceship
 [24]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/samples/03-fps-independent-movement.png
 [25]: https://github.com/asantee/ethanon-samples/tree/master/quick-start/03-fps-independent-movement
 [26]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/samples/04-audio-samples.png
 [27]: https://github.com/asantee/ethanon-samples/tree/master/quick-start/04-audio-samples
 [28]: https://dl.dropbox.com/u/42072982/ethanon_share/gfx/samples/05-buttons-and-scene-change.png
 [29]: https://github.com/asantee/ethanon-samples/tree/master/quick-start/05-buttons-and-scene-change