# Preparation

To be able to check the settings of the capture-card install the v4l2 tools
```
sudo apt install qv4l2
```
Then open that tool and select input, colormode and resolution and hit play. This will set the parameters and open a tv window and displays video. In most cases it is a good idea to stop the playback again, as it can interfere with the teletext capture.

Before capturing any teletext data from /dev/vbi0 it is a good idea to tune to best decodeable teletext. You can use vbiview to do this. Vbiview can directly read from the device which usually is the capture device.
```
teletext vbiview /dev/vbi0
```
Then check the displayed lines. Green lines are the ones recognized as teletext. By clicking on them they are live deconvolved to stdout aka the terminal window. Tune your VCR for the best decode you can get. So the better you tune your VCR, the better a line is readable. This can take a while. Also it can be, that it differs from tape to tape. Especially longplay recordings are tricky and it can be a hit or miss to be able to deconvolve them.

Alternatively use
```
teletext deconvolve /dev/vbi0 -r 0
```
This will deconvolve the top line and is acceptable to tune the VCR as well. But be aware, that deconvolve might not be realtime and changing settings on the VCR might materialize with a lag of several seconds.

Sometimes non teletext data is recognized as teletext. There is no solution to it yet, only a workaround. To omit lines from deconvolve, the raw VBI stream has to be edited in an editor like virtualdub2 and the miss-detected lines need to be overpainted with black.