# Project Afterglow

**A photo studio for group pose in Final Fantasy XIV.** Pose your character, turn their eyes to the camera, light the scene, pick a look made for your very shot, and take the photo. All of it happens in small windows right over your game.

Afterglow is a plugin for Dalamud. **It is in a closed test and opens only with a key.** Keys come from Chocomisu.

## What makes it special

- **One click sets up your whole shot:** eyes, focus, light and a straight camera.
- **Bodies move like bodies.** Drag a hand, and the elbow and the shoulder follow.
- **You see it before you choose it.** Poses, faces, hands and lighting are shown on your own character, and looks on your own shot.
- **It paints its own looks,** up to 32 at a time, made for what you see right now. You don't need ReShade, GShade or any preset. More under [Our own shader](#our-own-shader).
- **Photos can be far larger than your screen,** up to four times as wide and high, with real detail.
- **Nothing gets lost.** A saved shot brings back its camera, light, eyes, poses and look, even weeks later. Your group pose also saves itself about once a minute.

## Install

1. In the game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste this link, press the **+**, and save:

   ```
   https://raw.githubusercontent.com/Nainaiowo/project-afterglow/main/repo.json
   ```
3. Type `/xlplugins`, search for **Project Afterglow** and install it.
4. A small window asks for your key. Paste it and press **Unlock**.

That's all. You enter the key once, and updates keep it. Now open group pose: the toolbar of Afterglow is at the bottom of your screen. You can also type `/afterglow` or `/glow` anywhere.

## What it does

The buttons on the toolbar open small windows. Here is what is in them, from left to right.

### Afterglow

The quickest way to a good photo.

- *Set up this shot* turns the eyes to the camera, keeps them sharp, adds light that fits, straightens the camera and stops the time of day, so the sun stays where it is. You choose which of these it may do.
- *Shot check* tells you what could be better, mostly with a button that fixes it.
- *Ideas* takes pictures of your shot with other framings, angles, lenses, lights and eye directions. Click the one you like.
- Type what you want to do into the search, and Afterglow finds it, even when you call it something else.
- *Main window* has everything in one large window.

### Camera

Three small pads take the camera around your character, slide it, or let it look around.

- There are buttons for close-up, portrait, half body and full body, and sliders for distance, tilt and lens. The face can keep its size while you change the lens, so only the background changes.
- *Straighten* takes away the tilt. *Clear view* moves the camera aside when a wall or an object covers the face.
- *Views* keeps your camera positions, each with a picture.
- *Frame* has 23 photo shapes, any shape of your own, and eleven kinds of guide lines.
- For tall photos, turn the camera on its side. The large preview shows the photo upright, and you can drag lights and body parts right in it.
- *Don't let Afterglow move the camera* leaves it to your mouse and to other plugins. A right-click on *Camera* on the toolbar does the same, and another one lets Afterglow move it again.

### Free camera

Fly through the place with the keys and the mouse, and take photos while you fly. *Stop flying* brings the camera back, *Stay here* keeps it where you are.

### Pose

The body moves the way a body moves. Drag a dot on your character, and the rest follows.

- *Body* moves and turns every part, with the mouse, small pads or exact numbers. Let a hand touch a cheek or a table, and it stays there. There are also 67 gestures.
- *Face* has 78 expressions, as strong as you like, and sliders for lips, cheeks, brows, lids and nose.
- *Hands* has 48 hand shapes, and every finger can be moved, too.
- Face, hair, hands, feet, tail and clothes each open large, so small parts are easy to catch. *Find a part* knows them all by their everyday names.
- *Motion* has the emotes and over a thousand motions from the story. Stop one anywhere and pose on from there.
- Your character holds still as soon as you touch them, and goes on after *Stop posing*.
- Mirror a pose, move both sides at once, copy it to another character, or send it to a friend as text.
- `/glow pose` saves your pose anywhere, even in the middle of a dance.

### Light

Lights that fit the place in front of you, with the face as bright as it should be.

- *Light this shot* makes the light for what you see. *From a photo* copies the light of any photo you like.
- There are fifty lighting presets, each shown on your own face.
- *Where I click* lights the spot you click. Lights can flicker like a candle, or throw one of 33 patterns, from window blinds to hearts.
- *Darken the place* makes a bright place dark enough for your own lights. *Scene light* sets it by hand.
- *Sky* changes the time and the weather, which only you see. *Best skies* tries them all and shows what suits your shot. *The whole day* shows every hour in every weather.

### Eyes

Eyes that really look into the camera, at someone else or at any spot.

- A note tells you when they can't turn that far. Head and shoulders can help.
- One click lets everyone look at the camera, or at each other.
- *Focus* keeps an eye sharp, whatever moves, and blurs the background like a real camera.

### Looks

One click changes the whole mood of your shot: colours, light, glow and mist. Everybody can use it, and there is nothing to install.

- Afterglow makes up to 32 looks for the shot in front of you. *More ideas* makes new ones, five more times.
- Point at a picture to try it in your game, and click to keep it. The look you chose never changes by itself, even when you move the camera or change the lights.
- *Strength* makes it as gentle as you like. Hold the eye button to see your shot without it.
- Photos have the look, saved shots remember it, and undo takes it back.

Why these looks are so good is under [Our own shader](#our-own-shader).

### ReShade or GShade

Do you already use one of them? Keep it, it works with everything here.

- Your own preset stays on, and looks from Afterglow work together with it. Use a look, your preset, or both at once.
- Afterglow never changes your presets, and never switches to another one on its own.
- Your photos show exactly what you see: the look and the effects of your preset.

### Photo

Photos never have any windows in them.

- Take them as large as your screen, in 4K, or up to four times as wide and high. That is real detail, not an enlarged picture.
- *Close-ups of everybody* makes hair, lashes and earrings in large photos much finer.
- *Real lens* blurs the background like a real camera. The lights in it can become hearts or stars.
- *Reference sheet* shows your character from all sides in one picture, for example for an artist.
- *Save for painting* also saves a mask of the character, a picture of how far away everything is, the main colours and notes about the light, for Clip Studio, Photoshop and the like.

### Saved

- *Save shot* keeps everything: camera, light, eyes, poses and look. Every photo and every screenshot you take in group pose saves its shot, too.
- Go back to any of them, with everything or only a part, like the light. You can also compare two shots.
- Pose files from Ktisis, Brio, Anamnesis and CMTool are shown on your own character. Old and broken ones are put right first. Use them as strong as you like, mirrored, or without some parts.
- Your group pose saves itself about once a minute. Open group pose in the same place within a day, and Afterglow offers you the last one.

### Always at hand

- *Undo* and *Redo* work for pose, eyes, light, focus, camera, sky and looks.
- *Freeze* stops everyone, hair and clothes included.
- *Show* chooses the dots, light icons and guide lines you see over the game. They are never in a photo.
- *Preview* shows the photo as it will be.
- The small windows are only as large as they need to be, so you can see your character. Drag them anywhere, and drag an edge to change their size.
- Afterglow needs no other posing tool, and works next to Brio and Ktisis. With Brio you can go back and forth: the pose you made is there as soon as you switch, and undo brings yours back.
- Everything Afterglow does by itself can be switched off.

To see the changes of every version, click *Afterglow* on the toolbar, then *What's new*. Afterglow also tells you in chat when a new version is out. For that it looks at the download list on GitHub about once an hour, and the settings have a switch to turn it off.

## Our own shader

**This is the part we are proudest of.** Other shaders paint over a picture. Ours knows who is in it.

A ready-made preset was made for another place, another light and another character, and you can only hope that it fits. Afterglow does it the other way round: it looks at your shot first, and then makes the looks for it.

### What it is

A shader is a small program that paints over the picture of the game, many times a second. Glow, mist and film colours are made that way. ReShade and GShade presets are put together from many of them. Those are the files that end in .fx.

Afterglow brings its own, written from scratch to make characters in group pose look their best. It is built in. There is nothing to install, nothing to set up, and you don't need any other shader.

### How it works

1. **It looks at your shot.** Is it day, or are there lamps? How far does the place go? Where is the sun, and does something cover it? Who is in the photo, where are their eyes, and what colour is their skin?
2. **It makes looks just for this shot.** Each one is tried on a small picture first. Is the face bright enough? Is the skin still the right colour? Is anything burnt out, pitch black or milky? What went wrong is put right, and only the best looks make it into the window, each one different from the others.
3. **It paints the one you choose,** right in your game, in four steps:

| Step | What it paints |
|---|---|
| **Light** | Soft shadows where things touch, and light that bounces from coloured things onto what is next to them. Your character really stands in the place. |
| **Air** | Haze that gets thicker with the real distance, rays of sun between the trees, and mist on the ground. What is close stays clear, like a face. |
| **Lamps** | Little stars on lamps, long streaks of light like in the cinema, and a star on the sun, but only when the sun is really in the photo. |
| **Colours and skin** | The colours of the whole place, the glow, calm skin and bright eyes, and film grain at the very end. |

Not every look uses all of it. Each one takes what suits your shot.

### Why it is so amazing

- **It knows who it is painting.** Other shaders usually get only the finished picture and how far away things are. Ours also knows who is a person, where their face and both eyes are, what colour their skin has, and where the sun stands.
- **Skin stays skin.** Pores and shapes stay, and only the blotches between them get calm, the way a photo retoucher works. Everyone in the photo is painted with their own skin colour, pale or dark.
- **Faces, eyes and hair keep their colours.** A face looks less orange under a lantern, eyes get a touch of light, white hair stays white, and the shine on golden hair stays golden.
- **Lamps glow like they do for your own eyes.** Scientists have measured how an eye sees a bright light, and the glow follows that curve.
- **Skies stay smooth.** Everything is calculated as light and rounded only once, at the very end, so an evening sky doesn't get stripes from it.
- **One shader instead of a whole pile.** It does 17 jobs at once, from soft shadows to film grain, that a preset needs many different shaders for. Here they all come from one hand, so they fit together.
- **66 settings, and you never have to touch one.** That is how much there is behind each look. Afterglow sets all of it for your shot, and you only choose the picture you like.

### With ReShade or GShade?

- You don't need either of them.
- If you use one, your own preset and a look work together. Afterglow paints its look first, and the effects of your preset go on top, each of them once.
- Choose, change or remove a look, and your preset stays as it is. Choose another preset in ReShade or GShade, and your look stays as it is.
- It also works with REST, an add-on for ReShade that keeps effects off the game's interface. You don't need to have it. ReShade needs its version with full add-on support for REST, and REST can crash the game at startup if you also use DXVK.
- Is it too much of a good thing with both? Lower the *Strength* of the look, or switch off some effects in ReShade or GShade.

A look is extra work for your graphics card, most of all on a 4K screen. If your game gets slow, take the look off while you pose, and put it on again for the photo. Looks don't work yet while your game runs in HDR. The window tells you then.

## Your key

- A key is for one PC, unless you were told otherwise. On a second PC it is refused, and the first one keeps working.
- For a new PC, ask Chocomisu to free the old one.
- To check the key, Afterglow sends the key, a scrambled number for your PC and its own version to its key server. Your name, your character and your pictures are never sent.
- If your PC can't find that server, Afterglow asks Cloudflare's public address book (1.1.1.1) where it is.
- After that it asks again quietly about once a week. If the server can't be reached, Afterglow keeps working for up to two weeks.
- After an update Afterglow needs that server once before it opens. If it can't be reached, Afterglow tries again by itself.

## If something is wrong

- **Test everything** in the settings, or `/glow test`, tries each part in your own game, puts everything back and says what does not work and why.
- When something looks wrong, type `/glow wrong` right then. Afterglow writes down what is going on at that moment.
- **Show the file** in the settings opens the folder with the problem log. Send the newest file to Chocomisu, together with what you did. There are no names in it, and characters are only numbered.
- If you still have the older Afterglow (called Eidos inside Dalamud), turn it off. Everything you saved there comes along by itself.
