### How to Install ffmpeg

#### Step 1 - Download and Install
Go to [https://www.ffmpeg.org/download.html]() and select your download package.

#### Step 1a - Add Environment Variables
You must add environment variables for both ffmpeg and ffprobe if you're looking to use the ffmpeg node module. The paths **MUST** include the executable. See below for a working example:

```
FFMPEG_PATH C:\ffmpeg\bin\ffmpeg.exe
FFPROBE_PATH C:\ffmpeg\bin\ffprobe.exe
```

### How to Use

#### Step 1 - Copy File to ffmpeg\\bin
Copy the mp4 file into `ffmpeg\bin`.

#### Step 2 - Probe MP4 to Get Metadata Stream
The metadata stream is stored in the `.mp4` video file itself alongside the video and audio streams. We can use `ffprobe` to find it:

```
C:\ffmpeg\bin> ffprobe GH010048.mp4

[SNIP]
Stream #0:3(eng): Data: none (gpmd / 0x646D7067), 37 kb/s (default)
   Metadata:
     creation_time   : 2018-02-16T11:04:46.000000Z
     handler_name    : GoPro MET
[SNIP]
```
We can identify it by the `gpmd` in the tag string - in this case it's id 3.

#### STEP 3 - Extract Metadata Stream
We can then use `ffmpeg` to extract the metadata stream into a binary file for processing:

`ffmpeg -y -i GH010048.MP4 -codec copy -map 0:3 -f rawvideo GH010048.bin`

### How to Install Go
#### Step 1 - Download Go
If you have not already done so you must download [Go](https://golang.org/dl/).

#### Step 2 - Install Go
Make life easy for yourself and install Go in `C:\Go`.

#### Step 3 - Confirm Environment Variables
Confirm that the `GOROOT` environment variable has been added to the System Variables.

#### Step 4 - Test Installation
Once again, make life easy for yourself by creating a Go directory in your user profile and add `src` folder to it (e.g. `C:\Users\acanoune\go\src`). If you choose to use another directory your will need to set the `GOPATH` environment variable.

Inside `src` create another folder called `hello` and inside that folder create a file called `hello.go`.

Copy this code into the file:

```
package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}
```

Then build it with the `go` tool:

```
C:\Users\acanoune\go\src\hello> go build
```

Finally, execute it:

```
C:\Users\acanoune\go\src\hello> hello
```