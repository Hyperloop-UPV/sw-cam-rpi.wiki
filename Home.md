# Documentation for Raspberry Pi 5


<p align="center">
    <img width="30%" src="https://github.com/HyperloopUPV-H8/software/wiki/logo.png">
</p>

# Index
[[1. Specifications]]

Raspberry Pi 5
ElGato Cam  

[[2. Raspberry Pi code]]


If you access the raspberry via ssh you will see the next code in the networking directory:

## Script Breakdown in Markdown

Below is a breakdown of the script, explaining each part of the command line and its purpose.


### Environment Variable Setup

```bash
_BACKEND_ADDR=192.168.0.9 
_BACKEND_PORT=9090 
_PKT_SIZE=1450 ()
_BITRATE=200M
_GOP=30
_FRAMERATE=30
_RTCP_PORT=9089
```
- **`_BACKEND_ADDR=192.168.0.9`**  
  Holds the IP address of your backend server (though in the script, the IP is still hard-coded in the FFmpeg command).

- **`_BACKEND_PORT=9090`**  
  A placeholder for the RTMP server port or another service port.  

- **`_PKT_SIZE=1450`**  
  Suggestive of an MTU-friendly packet size.  
  *(Currently not used in the FFmpeg command; more relevant for RTP/UDP streaming.)*

- **`_BITRATE=200M`**  
  Sets the target bitrate to **200 Mbps**.  
  *(Extremely high for a 720×480 stream, but could be useful for near-lossless streaming on a LAN.)*

- **`_GOP=30`**  
  Group of Pictures size (distance between I-frames).  
  *(A common default is 30 for 30 fps, meaning one keyframe per second.)*

- **`_FRAMERATE=30`**  
  Sets the frame rate for both capture and output (30 fps).

### FFmpeg Command Explained, Term by Term

```bash
sudo ffmpeg \
  -f v4l2 \
  -video_size 720x480 \
  -framerate 30 \
  -i /dev/video0 \
  -vf scale=720x480 \
  -c:v libx264 \
  -aq-mode 2 \
  -psy true \
  -profile:v main \
  -pix_fmt yuv420p \
  -preset ultrafast \
  -tune zerolatency \
  -x264-params bframes=0 \
  -g $_GOP \
  -b:v $_BITRATE \
  -maxrate $_BITRATE \
  -bufsize $_BITRATE \
  -r $_FRAMERATE \
  -c:a copy \
  -f flv rtmp://192.168.0.9/raspi3/stream
```
- **`sudo ffmpeg`**  
  Runs FFmpeg with superuser (root) privileges. Useful if `/dev/video0` requires elevated permissions.

- **`-f v4l2`**  
  Specifies the input format (Video4Linux2), commonly used for Linux webcam or capture devices.

- **`-video_size 720x480`**  
  Requests a capture resolution of **720×480** from the camera/device.

- **`-framerate 30`**  
  Sets the capture frame rate to **30 fps**.

- **`-i /dev/video0`**  
  Indicates the **input device**, often the default webcam or capture device on Linux.

- **`-vf scale=720x480`**  
  Applies a **video filter** (`-vf`) to **scale** the frames to 720x480 if the source differs.

- **`-c:v libx264`**  
  Encodes the **video** using the **x264** software encoder for H.264.

- **`-aq-mode 2`**  
  Adjusts **adaptive quantization** for x264. Mode 2 is''Auto-Variance AQ'' optimizing bit distribution for better perceived quality.

- **`-psy true`**  
  Enables **psychovisual optimizations** in x264, improving perceived visual quality.

- **`-profile:v main`**  
  Specifies the H.264 **Main** profile. Balances compatibility and features.

- **`-pix_fmt yuv420p`**  
  Sets the **pixel format** to **YUV 4:2:0** (planar), the most common format for H.264.

- **`-preset ultrafast`**  
  Chooses the fastest encoding preset to reduce CPU usage and latency (less compression efficiency).

- **`-tune zerolatency`**  
  Minimizes buffering for real-time streaming, further reducing latency.

- **`-x264-params bframes=0`**  
  Disables B-frames, preventing extra encoder delay and maintaining low latency.

- **`-g $_GOP`**  
  Defines the GOP size (Group of Pictures).

- **`-b:v $_BITRATE`**  
  Sets the **target bitrate**.

- **`-maxrate $_BITRATE`**  
  Caps the **peak bitrate** at the same value, preventing sudden spikes.

- **`-bufsize $_BITRATE`**  
  Defines the **rate control buffer size**, used alongside `-maxrate` to handle bitrate fluctuations.

- **`-r $_FRAMERATE`**  
  Forces the **output** frame rate (e.g., 30 fps).

- **`-c:a copy`**  
  Copies the **audio** bitstream without re-encoding, if audio is present.

- **`-f flv`**  
  Outputs in the **FLV container** format, typically required for RTMP streaming.

- **`rtmp://192.168.0.9/raspi3/stream`**  
  The **RTMP** destination URL, usually `<server>/<application>/<stream-key>`.

- **`exit 0`**  
  Ends the script with a **success** status once FFmpeg is stopped or completes.
