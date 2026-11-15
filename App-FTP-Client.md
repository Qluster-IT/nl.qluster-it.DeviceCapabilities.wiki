# FTP Client integration

[Home](Home) · [Camera fields](AVD-Camera-Fields)

FTP Client can supply images to an AVD Camera field. This optional Flow
connection uses an **Image** token, not a plain-text file URL.

## Set up and test

1. Make an [FTP connection and small file test](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Getting-Started)
   work with an image you are allowed to access.
2. Create and save an AVD Camera field. Set its refresh interval to `0` if
   Flow updates should be its only image source.
3. Use FTP Client's **Get an Image Token** for the test file.
4. Pass **Image** to the AVD's **Set Camera Image** action and check the display.

For a folder of images, follow the [complete FTP camera walkthrough](AVD-Camera-Fields#example-display-images-from-an-ftp-folder).
That workflow also uses [JSON Handler](App-JSON-Handler) to loop over paths.
Each update replaces the selected camera image; it is not automatically a
timed slideshow. Generate image tokens close to their use.
