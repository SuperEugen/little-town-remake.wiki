# GameMaker

I found the [GameMaker tutorial](https://gamemaker.io/de/tutorials/little-town-gamemaker-tutorial) very good and this small adventure game was what I was looking for to create myself. There are several videos and a 300 pages PDF document explaining all the steps.

I found GameMaker a little easier to get started for beginner game developers but Godot is not that much more difficult. Godot is more advanced overall. The GameMaker user interface is less appealing to me and feels not as fluid.

One can find more examples and better support for Godot than for GameMaker problems. Godot also has a market place where third parties can offer Godot plugins.

# Godot

In Godot you can program your game using several different programming languages. To this point I only use GDScript. The Godot game engine follows similar concepts as the GameMaker engine but can be extended with plugins. Often used tasks or concepts like state machines or a dialogue system can be added. You have to understand these concepts and that adds to the learning curve in the beginning, but later you can save time and you can simplify your own code. I started with the plain Godot engine and added later some assets from the AssetLib.

## ToDo Manager

This is a plugin that helps managing your code. It is simple to use, you don't have to learn new programming concepts or software patterns. It is also a good start to familiarise yourself with the AssetLib and learn how to use plugins.

## Dialogue Manager 3

## Quest System 2

## Godot State Charts

# GitHub

Because GitHub is so widely used I think it is a very good idea to integrate this tool early on in your game development journey. It is not only a version control system but also a place to share your files with others.

## Project

This is mainly used for a [Kanban board](https://en.wikipedia.org/wiki/Kanban_(development)) for the development issues or tasks. Since I use it as a solo developer I simplified it for my needs. 

## Time tracking

I will try to use some of the projects functionalities offered by GitHub to keep track of the time planned and actually used to complete the steps / issues of the project.

## Wiki

Beside the Readme.md of the GitHub repository a wiki is a more detailed documentation of the development project. It can only be used when the repository is set to public.

# Moho

Moho is an animation program available on Mac and PC. There are 2 versions, Debut and Pro. I use the Pro version 14.4. You draw everything using vectors and can apply brushes to your strokes. In the end I export every drawing and every animation to PNG sequences. An alternative to me would be to use Affinity Designer. Moho has the advantage to let you create animations using several techniques, Frame by Frame, Motion Graphics, Skeletal Animations and Mesh deform Animation and any combination of these. One more advantage of Moho is that you can animate on the vector level of the images. I.e. you can move vector points and not only the mesh of the bitmap image. It is possible to do the animations completely in Godot using just separated parts of your images, i.e. body, arms and legs as separate objects.

## Bitmap vs Vector

## Frame by Frame animation

## Motion Graphics

## Skeletal or Bone animation

## Mesh deformation animation

# Other Tools

## imgur

This is just a space to store screenshots and other images that I use for the project documentation.

## Apple Developer Website and keychain access

To deploy an executable game that is playable on a Mac you have to follow some security rules. Your code has to be signed with an Apple developer account id. You get this on the Apple developer website. It is all handled by certificate files that have your name in it and a specific task you can do with them. You download these certificates from your Apple developer website account and store them in your keychain on your Mac. These certificates are identified by their name in the keychain and you have to put this name into the corresponding property field when you want to export your game in Godot. Without following this procedure you can only run the game within the Godot game engine itself, not as a standalone app.

As an additional step you can notarize your game by uploading it to Apple and let them check that it doesn't contain any harmful parts of code.

## EZAudioCut

I use EZAudioCut instead of the build in iPhone audio recorder because this app can adjust the volume of clips. Using an iPhone makes it easy to transfer the recordings to the Mac. I record in WAV format.

## GarageBand

To create some background music and short music clips I use GarageBand and standard Apple Loops. The background music is less than 3 minutes in length, the short clips only 20 seconds. Everything is converted to OGG file format using VLC.
