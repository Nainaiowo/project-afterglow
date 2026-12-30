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

- **Shot** looks at your picture and says what could be better, mostly with a button that fixes it.
- **Pose** moves the body the way a body moves. Pull a hand, and elbow and shoulder follow. There are gestures, hand shapes, expressions, rings and arrows, and every single bone. Old and broken pose files are put right before they are used. Every pose is shown on your own character, and the Motion tab has the emotes and motions of the game to pose on from.
- **Eyes** turns them to the lens, to someone else or to a spot.
- **Light** makes sets of lights for the shot in front of you. It has fifty looks, thirty-three patterns, lights on any spot you click, and light read from a photo. It also finds the best time and weather for a mood.
- **Focus** keeps an eye sharp, and photos can have the blur of a real lens.
- **Camera** has saved views, picture shapes of any size, eleven kinds of guide lines and a small window that shows the photo as it will be. For tall photos, turn the camera on its side: the large preview shows the picture upright, and lights, body and rings can be pulled right on it.
- **ReShade** reads your shot, its light and its colours, and makes a preset for it. It suggests looks made for that shot, or you choose one of 46 moods, each shown on your own picture. Afterglow builds them out of the shaders you have, iMMERSE or not. *Follow the scene* makes the look again by itself when the light changes, and ReShade shows it right away. That needs ReShade 6.3 or newer. Presets work with GShade too, and there you switch to them yourself.
- **Photo** takes 4K photos with real pixels, pictures up to four times as wide and high as the screen, and reference sheets from all sides.
- **Takes** remembers how every picture was made and brings it back, poses too.

It needs no other posing tool, and works next to Brio and Ktisis. Everything can be undone.

**What's new** at the bottom left of the window lists the changes of every version. Afterglow also tells you in chat when a new version is out. For that it looks at the download list on GitHub about once an hour, and the settings have a switch to turn it off.

## Your key

- A key is for one PC, unless you were told otherwise. On a second PC it is refused, and the first one keeps working.
- For a new PC, ask Chocomisu to free the old one.
- To check the key, Afterglow sends the key and a scrambled number for your PC to its key server. Your name, your character and your pictures are never sent.
- If your PC can't find that server, Afterglow asks Cloudflare's public address book (1.1.1.1) where it is.
- After that it asks again quietly about once a week. If the server can't be reached, Afterglow keeps working for up to two weeks.
- After an update Afterglow needs that server once before it opens. If it can't be reached, Afterglow tries again by itself.

## If something is wrong

- **Test everything** in the settings, or `/glow test`, tries each part in your own game, puts everything back and says what does not work and why.
- `/glow wrong` notes a problem that only you can see.
- Settings has a button that shows the log. Send that file to Chocomisu, together with what you did. It names nobody, and characters are only numbered.
- If you still have the older Afterglow (called Eidos inside Dalamud), turn it off. Your settings, shots and looks come along by themselves.
