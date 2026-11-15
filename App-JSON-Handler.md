# JSON Handler integration

[Home](Home) · [FTP Client](App-FTP-Client)

JSON Handler can repeat a Flow for each image path returned by FTP Client.
This optional workflow updates one AVD Camera field with successive images.
JSON Handler itself does not fetch files or create image tokens.

## Set up and test

1. Install [JSON Handler](https://github.com/Qluster-IT/nl.qluster-it.JsonHandler/wiki/Getting-Started)
   and make [one FTP image update](App-FTP-Client) work.
2. Follow the [folder-image walkthrough](AVD-Camera-Fields#example-display-images-from-an-ftp-folder).
3. Connect FTP Client's **Files (JSON)** to the loop starter's **Collection**.
4. In the matching receiver, connect **Item as text** to the FTP image action's
   path input, then connect **Image** to **Set Camera Image**.
5. Test with a small collection containing only suitable image paths.

Keep starter and receiver names identical. Folder listings can contain folders
and non-image files. Add timing separately if a viewer must see each image;
rapid updates may only leave the last image visible.
