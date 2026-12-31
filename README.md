# DSA Studio

[Open DSA Studio](https://anant23452.github.io/dsa-studio/)

A JavaScript practice and teaching workspace with 28 chapters, 61 lessons, 122 patterns and 244 problems. Open **Practice desk** for a warm-up or **Course library → Arrays → Video 01** to start the course.

## Moving from the downloaded HTML

On the original device, open the old file in the same browser you used for practice. Choose **Export progress**. Open the live app and choose **Import backup**. Your existing local data does not move automatically between web addresses.

## Keeping progress across computers

1. On the first computer, open the live site in Chrome or Edge and click **Sync progress → Create sync file**. Save a new JSON file inside a private folder already synced by OneDrive, Google Drive or Dropbox.
2. Wait for the app to say **Synced** and for your provider to finish uploading the file.
3. On the other computer, click **Sync progress → Open sync file**. Choose the same file in your locally synced folder. Grant access to that file if prompted.
4. Changes save automatically. You can also choose **Sync now**. Sync checks the file when you return to the app and periodically while the tab is visible. If your browser forgets permission, reconnect the same file.

**Synced** means the app has read or updated the selected file. The sync provider handles delivery between devices. Avoid editing on two computers while the folder is offline. Updates to separate entries merge. For edits to the same entry the latest timestamp wins. Keep device clocks accurate. Browsers without file access, including some mobile browsers, can use **Export progress** and **Import backup** to transfer a copy.

## Data and privacy

- The public site contains the lessons and a snapshot of a public GitHub solution index. It does not commit your attempts to this repository.
- Your personal data lives in browser storage and the progress file you choose. The file includes draft code, ink, notes, attempts, review dates and recording details. It is readable JSON. Keep it out of public folders, source control and shared machines.
- Video files are downloaded separately. The browser asks for screen and microphone access on demand.
- Only run code and import progress files you trust. The included sample checks do not replace the LeetCode judge.
- Back up your progress before clearing browser data or changing devices.

## Development

The site is static. Serve this directory with `python -m http.server 8000` and open [localhost](http://localhost:8000). GitHub Pages publishes from the root of `main`. There is no build step or API key.

DM Sans is embedded under the SIL Open Font License. Its license is included in the HTML. LeetCode links open the original problem pages.
