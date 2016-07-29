`set current=%cd%`

`cd /d DIRECTORY`

`rem transcode the files`

`for /r %%i in (*.mp4) do ffmpeg -i "%%i" -c:v h264_qsv -b:v 2000k -c:a aac -strict -2 "c:\temp\%%~ni_2000.mp4" -c:v h264_qsv -b:v 800k -c:a aac -strict -2 "c:\temp\%%~ni_800.mp4"`

`cd %current%`
