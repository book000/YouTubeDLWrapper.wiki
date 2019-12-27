# Troubleshooting

Please see this page when an error occurs or when it does not work.

## I get the error message "The program can't because MSVCR100.dll is missing from your computer".

Download and install `Microsoft Visual C++ 2010 Redistributable Package (x86)` from [Microsoft Official Download Center](https://www.microsoft.com/ja-jp/download/details.aspx?id=5555).  
After installation, try launching the application again.

## After pressing "Download Start" and downloading, some video files show "Error".

Output when an error occurs in `youtube-dl.exe` which is a wrapper of this application. As an example, it often happens when `youtube-dl.exe` has not been supported yet because there is an update.  
Press the `YouTubeDLUpdate` button in the center of the application and try the update.

### When downloading a long video uploaded to nicovideo.jp, "ERROR: unable to download video data: HTTP Error 403: Forbidden" occurs and the download ends on the way.

This is due to the compatibility between youtube-dl and nicovideo.jp (the relationship between heartbeats). Downloading is possible if you try repeatedly and download to 100%, but we do not recommend it.