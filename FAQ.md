# Here are some frequently asked questions we receive.

### Am I allowed to sell my games? Is it free?
    Yes you are. Yes it is free.  
  
### What programming language does it use?
    It uses AngelScript, which is quite similar to C++, C# or Java.  
  
### Are there any games made with Ethanon?
    As the game engine is quite new, and it's not yet finished (there are many features to be implemented specially to the editor), there aren't many games made with it yet. You can check our [game gallery][1] to see some of the games that already use EE. If you have published anything that uses Ethanon Engine, please, [let me know][2].  

    [1]: http://www.asantee.net/ethanon/index.php?p=gamegallery
    [2]: http://www.asantee.net/ethanon/?p=home#contact
  
### Can I make on line games with it?
    Yes, but for now only if you know any C/C++ network library and write your own Ethanon Engine plug-in that binds the network functions and objects to AngelScript. Check the documentation to learn how to do that.  

    There are plans for native network functions bindings and objects, but the priority right now is the cross-platform version.  
  
### Can I protect my source code?
    Yes. Just distribute your game with the game.bin instead of the main.as file. The game.bin file will be automatically generated every time you run the machine.exe and it finds the main.as source-code.  
  
### How can I make my own normal maps?
    You can either use tools that convert bump maps (also known as height maps) to normal maps (many image editors such as Gimp or Photoshop have plug-ins for that), or you can make your models in a 3D object editor such as Blender or 3DS Max and use plug-ins to render their world-space normals.  
    
    A few links:  

    * [Creating normal maps for 2D characters][2]
    * [How not to make normal maps from photos or images][1]
    * [Creating and using normal maps][3]
    * [GIMP normal map plug-in][4]
    * [xNormal normalmapping tool][5]
    * [Normalmapping in 3ds max video tutorial][6]

    [1]: http://www.katsbits.com/tutorials/textures/how-not-to-make-normal-maps-from-photos-or-images.php
    [2]: http://www.asantee.net/ethanon/normalmap_tutorial/creating_normalmaps.pdf
    [3]: http://www.bencloward.com/tutorials_normal_maps1.shtml
    [4]: http://code.google.com/p/gimp-normalmap/
    [5]: http://www.xnormal.net/
    [6]: http://www.youtube.com/watch?v=66ulKGSkJVo
  
### How does the lightning system work? Is it actual 2D?
    It is based on three dimensional [normal maps][1], so we could say that it is partially 3D. Some would call it 2.5D, but we don't like this term at all since it might be ambiguous. It uses pixel/fragment shaders to compute lighting strength and attenuation over surfaces that are based on actual 2D sprites.

    [1]: http://en.wikipedia.org/wiki/Normal_mapping
  
### I like it. How can I help?
    Here are some suggestions:

    * Buy Ethanon-powered games if you have an [Android][1] or an [iPhone/iPad/iPodTouch][2]!
    * Text/video tutorials: feel free to make tutorials covering any aspect of EE and I'll be happy to add (or link, if you prefer) it to the official website.
    * Opinions and feedback: you may always keep me up-to-date about your impressions about the engine (the editor and the scripting language), showing where there's room for improvement.
    * Submit your game or demo: have you done anything with the engine? Share it! Send me a link to your projects site, your videos or screen shots.

    [1]: https://play.google.com/store/search?q=pub:Asantee
    [2]: http://itunes.com/apps/asantee

### Is Ethanon Engine commercial?
    It is free software, but it doesn't mean that it is not commercial. Your game studio may request features and get personal or group training. Contact me for more info: [Asantee Games](http://asanteegames.com.br/)
  
### Is it cross platform?
    The engine core doesn't include a single platform-specific line of code, so, yes it is. At this time, it has implementations for Windows, [Android](https://github.com/asantee/ethanon/tree/master/toolkit/Source/src/gs2d/projects/Android/Ethanon) and [iOS](https://github.com/asantee/ethanon/tree/master/toolkit/Source/projects/xcode) (both mobile versions depend on OpenGL ES 2.0 support). However, we are still working on better documentation and tutorials that show how to run your games on both mobile systems, so we will be able to provide an user-friendly SDK. But if you are an experienced [Android](https://github.com/asantee/ethanon/tree/master/toolkit/Source/src/gs2d/projects/Android/Ethanon) or [iOS](https://github.com/asantee/ethanon/tree/master/toolkit/Source/projects/xcode) programmer, you're already able to run it by yourself using the project templates included in the repository.  

    [Here are some more useful information](https://github.com/asantee/ethanon/blob/master/toolkit/Source/src/gs2d/projects/Android/Ethanon/build-how-to.txt).  

    Its multimedia objects don't have any working OpenGL implementation yet, so no MacOS or Linux support.  
  
### Is it necessary to know any programming language to make games with it?
    Yes. Ethanon Engine was not designed for non-programmers. The developer must have good understanding on game logic as well.  

### Is it powerful enough for a large RPG or even a RTS game?
    It probably is. Although its power hasn't been extensively explored yet, the scripting system probably offers all necessary features. Also, the spatial hashing culling system should support very large scenes without problems.  
  
### What EXE file should I distribute with my game?  
    You should distribute your game with the machine.exe file and your main.as (source-code) or the game.bin file (byte code file, in case you don't want to share your source-code). When your game is finished, you can rename the machine.exe to whatever_the_name_of_your_game_is.exe.  
  
### What language should I learn an how much should I know to make my own games?  
    C/C++ programming skills are pretty much recommended. How much you should know depends on how complex you want your game to be. Game logic understanding is essential. If you have no idea what a game loop is, or how animation and vector math works, you should google it and understand it before using Ethanon Engine.  