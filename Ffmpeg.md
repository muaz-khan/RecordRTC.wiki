> This wiki page explains how to install ffmpeg on CentOS and Ubunto; and how to use ffmpeg with RecordRTC.js

## Install Ffmpeg

1. [CentOS](https://trac.ffmpeg.org/wiki/CompilationGuide/Centos)
2. [Ubuntu](https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu)
3. [Other OS/platforms](https://trac.ffmpeg.org/wiki/CompilationGuide)

Here is how to install ffmpeg on Mac OSX:

```
# Make sure you have homebrew installed. Then run following command:
brew install ffmpeg --with-libvpx --with-theora --with-libogg --with-libvorbis
```

Sometimes ffmpeg installations miss to copy `libz.so.1`. Here is how to fix such issues:

```
cp - /lib64/libz.so.1 /usr/local/lib/
```

## Ffmpeg-asm.js

Resources & Demos are available here:

* https://github.com/muaz-khan/WebRTC-Experiment/tree/master/ffmpeg

## Convert WebM into mp4

```
ffmpeg -i video.webm -vcodec h264 -i audio.wav -acodec libfaac out.mp4
```

You can use above command within following demos:

1. [RecordRTC-to-Nodejs](https://github.com/muaz-khan/RecordRTC/tree/master/RecordRTC-to-Nodejs)
2. [RecordRTC-over-Socketio](https://github.com/muaz-khan/RecordRTC/tree/master/RecordRTC-over-Socketio)
3. [PHP and Ffmpeg](https://github.com/muaz-khan/RecordRTC/tree/master/PHP-and-FFmpeg)
4. Other demos [here](https://github.com/muaz-khan/RecordRTC)

E.g. here:

1. https://github.com/muaz-khan/RecordRTC/blob/master/RecordRTC-to-Nodejs/merger.bat#L2
2. https://github.com/muaz-khan/RecordRTC/blob/master/PHP-and-FFmpeg/save.php#L70