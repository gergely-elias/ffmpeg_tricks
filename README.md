# preview cropping
ffplay -i YI067001.MP4 -vf "crop=64:in_h:464:0"

# preview rotation + cropping
ffplay -i YI067001.MP4 -vf "rotate=15/1800*PI, crop=80:1080:454:50"

# concat files in mylist.txt
ffmpeg -f concat -i mylist.txt -c copy output.mp4

lines of mylist.txt look like:

file 'p1.mp4'

# trim time
ffmpeg -ss 00:01:00 -i example.mp4 -to 00:01:30 -c:v copy -c:a copy trimmed_example.mp4
