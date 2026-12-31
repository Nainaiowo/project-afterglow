# Project Afterglow

A helper for group pose photos in Final Fantasy XIV, as a plugin for Dalamud. Posing, eyes, light, camera and photos in one calm window.

**It is in a closed test and opens only with a key.** Keys come from Chocomisu.

## Install

1. In the game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste this link, press the **+**, and save:

   ```
   https://raw.githubusercontent.com/Nainaiowo/project-afterglow/main/repo.json
   ```
3. Type `/xlplugins`, search for **Project Afterglow** and install it.
4. A small window asks for your key. Paste it and press **Unlock**.

That's all. You enter the key once, and updates keep it. `/afterglow` or `/glow` opens the window, and it can open by itself with group pose.

## What it does

These are the pages of the window, and what they do for you.

### Shot

Tells you what could be better in your picture, mostly with a button that fixes it.

- *Set up this shot* does the eyes, the focus, the light, the horizon and the time of day in one click, or only the ones you choose.
- *Ideas* tries other framings, lenses, lights, times of day and weather, takes a picture of each, and you click the one you like.

### Pose

The body moves the way a body moves. Your character stands right on the page: pull a hand, there or on the picture in the game, and elbow and shoulder follow. Let it touch a cheek or a table, and it stays there.

- There are 67 gestures, 48 hand shapes and 78 expressions, each shown on your own character. Every single bone can be moved, too.
- Face, hair, hands, feet, tail and clothes each open large, and *Find a part* knows every part by its everyday name.
- Faces can be shaped by hand: lips, cheeks, brows, lids and nose.
- Your character stops as soon as you touch a bone or load a pose, and goes on after *Stop posing*.
- *Motion* has the emotes and over a thousand motions from the story. Stop one anywhere and pose on from there.
- *Saved* shows your pose files from Ktisis, Brio, Anamnesis and CMTool on your own character. Old and broken ones are put right first.
- `/glow pose` saves your pose anywhere, even in the middle of a dance.

### Eyes

Turn them to the lens, to someone else or to a spot. A note tells you when they can't turn that far.

### Light

Lights that fit the scene in front of you, with the face as bright as it should be.

- There are fifty looks, each shown on your own face, and thirty-three patterns from blinds to hearts.
- Click any spot to light it, or bring a photo and get the same light around your character.
- In bright places your lights come on top of the daylight. For looks that need the dark, *Turn the scene down* makes it dark enough, and *Scene light* sets it by hand.
- *Sky* sets the time and the weather, which only you see. *Best sky* finds the best of both for a mood, and *See the whole day* shows every hour in every weather at once.

### Focus

Keep an eye sharp, whatever moves. Photos can have the blur of a real lens, and lights in the background can become hearts or stars.

### Camera

Saved views, picture shapes of any size and eleven kinds of guide lines. A small window can show the photo as it will be.

- For tall photos, turn the camera on its side. The large preview shows the picture upright, and lights, body and rings can be pulled right on it.
- *Free cam* flies with the keys and the mouse. The camera comes back when you stop, or stays where you want it.
- *Leave the camera to me* keeps Afterglow away from the camera, so the mouse and other plugins have it to themselves.

### ReShade or GShade

Afterglow suggests looks made for the light and the colours of your picture, or you choose one of 46 moods. Each is shown on your own picture.

- Looks are built out of the shaders you have, with or without iMMERSE. Your own presets are never changed.
- *Automatic look* puts one on your game and keeps it fitting when the light changes. That needs ReShade 6.3 or newer, or a current GShade. With older ones you choose the finished preset there yourself.

### Photo

Pictures without any windows: as large as the screen, in 4K, or up to four times as wide and high, all with real pixels.

- Large photos can also look at everybody from close by, so hair and jewelry come out finer.
- Reference sheets show your character from all sides in one picture.
- *Save for painting* keeps the depth, a mask of the character and the main colours next to the picture, for Clip Studio, Photoshop and the like.

### Takes

Afterglow remembers how your photos and screenshots were made, and brings back all of it or only a part, poses too.

- Your group pose also saves itself about every minute. Open group pose in the same place within a day, and Afterglow offers you the last one.

### And everywhere

- It needs no other posing tool, and works next to Brio and Ktisis. With Brio you can go back and forth: the pose you made is there as soon as you switch, and undo brings yours back.
- *Search* finds everything in the window, also when you call it something else.
- Changes to pose, eyes, light, focus, sky and camera can be undone.
- Switches in the settings keep Afterglow away from the head, the eyelids, the blur or the sky.

**What's new** at the bottom left of the window lists the changes of every version. Afterglow also tells you in chat when a new version is out. For that it looks at the download list on GitHub about once an hour, and the settings have a switch to turn it off.

## Your key

- A key is for one PC, unless you were told otherwise. On a second PC it is refused, and the first one keeps working.
- For a new PC, ask Chocomisu to free the old one.
- To check the key, Afterglow sends the key, a scrambled number for your PC and its own version to its key server. Your name, your character and your pictures are never sent.
- If your PC can't find that server, Afterglow asks Cloudflare's public address book (1.1.1.1) where it is.
- After that it asks again quietly about once a week. If the server can't be reached, Afterglow keeps working for up to two weeks.
- After an update Afterglow needs that server once before it opens. If it can't be reached, Afterglow tries again by itself.

## If something is wrong

- **Test everything** in the settings, or `/glow test`, tries each part in your own game, puts everything back and says what does not work and why.
- `/glow wrong` notes a problem that only you can see.
- Settings has a button that shows the log. Send that file to Chocomisu, together with what you did. It names nobody, and characters are only numbered.
- If you still have the older Afterglow (called Eidos inside Dalamud), turn it off. Your settings, shots and looks come along by themselves.
