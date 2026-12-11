# Samaky Quest

Samaky Quest is a game-style volunteering page for students. A student signs up, picks a quest, and works through it one stage at a time, earning XP as they go. The plan is for it to live at quest.samaky.co.

## What's in it

- **Three quests:** Future Founders (business, with Junior Achievement), Full Plates (food and community, with Second Harvest Heartland) and Rondo Roots (culture, with Hallie Q. Brown).
- **Six stages per quest,** each one unlocking after the last.
- **XP and progress** for each stage, adding up to 850.
- **Sign-up** with name, email and an optional student ID. Students can make their own avatar by tapping the profile icon.
- **QR check-in** at the volunteer site.
- **A celebration stop** at a nearby restaurant, with a map.
- **A gratitude letter** the student writes to the nonprofit.
- **A certificate** the student can save as a PDF at the end.

## How it's built

Everything is in one file, `index.html`. It's a plain web page, so there's nothing to install: open it in a browser and it runs.

- Progress is saved in the browser on that device, so nothing is sent to a server yet.
- It loads a few free tools from the web: fonts, a QR code maker, a QR code reader and a PDF maker.
- A yellow demo mode lets you jump between stages to test them.

## Where this came from

This is the version built and tested in Claude as the Samaky Quest artifact, copied here on Dec 11, 2026 as the starting point. New changes should be made here from now on so this stays the one true copy.

This repo is private. The St. Thomas-branded certificate version is kept out of it on purpose.

## Not done yet

- Hosting: GitHub Pages from the `main` branch, at quest.samaky.co (the `CNAME` file sets the address).
