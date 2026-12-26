# Voice Recorder — Silandro (prototype)

Prototype v1 for Juan Mauricio's Silandro English classes.

Students choose class and unit, write their name or code, record up to two minutes,
listen, record again if needed, save a local copy, and send the final recording.

## Current state

- Recording, playback, re-recording, timer, level meter, and local download work in the browser.
- Google Drive is **not connected yet**. `config.js` has an empty endpoint, so Send clearly reports that it is a prototype and does not claim success.
- `apps-script/Code.gs` is prepared for the private Drive destination.

## Connect Drive later

1. Decide whether the destination account is the school account or `profesorjmt@gmail.com`.
2. Create a private Drive folder for the recordings.
3. Create a Google Apps Script project in that account and paste `apps-script/Code.gs`.
4. Replace `ROOT_FOLDER_ID` and the three class codes.
5. Deploy it as a web app, executing as the teacher, with access for anyone who has the link.
6. Put the web-app URL in `config.js` and set `requireClassCode: true`.
7. Test with the teacher's own voice before any student uses it.

The Drive folder itself must remain private. The class code reduces accidental or external submissions, but it is not strong authentication.
