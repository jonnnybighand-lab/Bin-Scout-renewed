# Bin Scout guide


## Add items
Start hands-free, then hold one item still in front of the camera. You can also take a single photo, record a video, or batch capture a whole bin.

## Voice commands
“yes” keeps the name. “no” renames it. Say a note, or “no note”. “keep”, “discard”, “donate” or “sell” tags it. “delete”, “again”, “read note”, “bin note …”, “move to Bin 1”, “move all to Bin 1”, “where is my …”, “stop scanning”, “home”.

## Find
Type or speak a name. Each result shows its bin and location. Tap it for the picture. Show all thumbnails lets you browse by sight.

## Bins
Add a bin and its location. Save label prints its QR code. Note sheet holds typed, voice, video and handwritten notes. Transfer or merge moves items between bins.

## Keeping your data safe
Items save on this phone automatically. Save backup often. Merge a backup adds a saved file back in.


# Bin Scout on Cloudflare Pages
1. Put index.html and functions/identify.js in a GitHub repository, keeping the folder.
2. In Cloudflare, create a Pages project from that repository. No build command; output directory is /.
3. Add secrets ANTHROPIC_API_KEY (from the Anthropic Console) and APP_PASSCODE (a long one you choose).
4. Redeploy, open the site and enter the passcode on first use.

The Cloudflare copy has no cloud save or cloud merge.

## Hands-free filing
“shoot”, “add to Bin 1”, “take away from Bin 1”, “switch to Bin 2”, “switch”, “new bin”, “sort”, “next”, “which bin”.

## Backup, restore, merge, print
All are on the Bins screen. Save backup makes a file. Restore replaces everything with that file. Merge adds it to what you have. Printable inventory saves a page to open and print.

## Notes and to-dos
Typed, voice, video and picture notes that are not tied to a bin. While scanning, say “to do …” or “read my to-dos”.
