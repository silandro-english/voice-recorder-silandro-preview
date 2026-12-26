# Voice Recorder — Silandro (prototype)

Prototype v2 for Juan Mauricio's Silandro English classes.

Students choose class and unit, write name and surname, record up to 90 seconds,
listen, record again if needed, save a local copy, and send the final recording.

## Current state

- Recording, playback, re-recording, timer, level meter, and local download work in the browser.
- Google Drive is connected through the Apps Script web app deployed from `juan.torres@icmerano1.edu.it` (execute as teacher, access: anyone with the endpoint).
- `apps-script/Code.gs` saves each recording in the matching private class/unit folder.

## Drive destination

The destination folders already exist inside the school-owned `Inglese I`, `Inglese II`, and `Inglese III` folders:
`Voice recordings/Unit 3` through Unit 8 for Inglese I/II and Unit 3 through Unit 6 for Inglese III.
Their IDs are in `apps-script/Code.gs`. The parent class folders are owned by
`juan.torres@icmerano1.edu.it` and shared only with Juan Mauricio's main account as writer.
The new subfolders were created through that main account, so Google lists the main account as their owner;
ownership cannot be transferred across organizations. Deploying Apps Script from the school account will make
submitted audio files school-owned.

1. Create a Google Apps Script project in `juan.torres@icmerano1.edu.it` and paste `apps-script/Code.gs`.
2. Deploy it as a web app, executing as the teacher, with access for anyone who has the link.
3. Put the web-app URL in `config.js`.
4. Test with the teacher's own voice before any student uses it.

The Drive folders must remain private. Students identify themselves with name and surname; there is no class code, by the teacher’s decision on 2026-12-26. The public endpoint should therefore only be shared with his classes.
