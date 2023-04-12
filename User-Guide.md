# Teletext Decode

This is a suite of tools for processing recorded teletext signals as
well as tools for processing teletext packet streams. 

The software has been tested with bt8x8, CX Cards & the DomesDayDuplciator capture hardware (VHS-Decode), but should work with any VBI capture hardware with nearly any appropriate configuration.

# Installation 

Download the repository via clone 

    git clone https://github.com/ali1234/vhs-teletext.git

Or via the green code box, local, download zip.

The decoder can use Nvidia Cuda or OpenCL acceleration to decode the data.

## Nvidia Cuda

In order to use CUDA accelarated decoding you need to use the Nvidia proprietary driver.

Enter into the directory

    cd vhs-teletext

To install with optional dependencies run:

    pip3 install -e .[CUDA,spellcheck,viewer]

If `Cuda` or `pyenchant` are not available for your platform simply omit them
from the install command.

## OpenCL

In order to use OpenCL you need to install pyopencl and the appropriate
opencl runtime for your card.

Install OpenCL

    pip install pyopencl  

Using OpenCL Decoding

When running the deconvolve command use `-O` option.

## Software Setup

In order for the output to be rendered correctly you need to use a specific
font and terminal:

    sudo apt-get install tv-fonts rxvt-unicode

Then enable bitmap fonts in your X server:

    cd /etc/fonts/conf.d
    sudo rm 70-no-bitmaps.conf
    sudo ln -s ../conf.avail/70-yes-bitmaps.conf .

After doing this you may need to reboot.

Finally, open a terminal with the required font:

    urxvt -fg white -bg black -fn teletext -fb teletext -geometry 41x25 +sb &

## Usage

Run each command with `--help` for a complete list of options.

<img src="https://user-images.githubusercontent.com/56382624/229307903-7fe3f190-36f9-4fdc-ab50-49496b616fe4.png"  width="800" height="">

Then Indexing and breaking it down into pages.

`.vbi` - VBI area data

`.t42` - Decoded Teletext Packets

`.tbc` - Time Base Corrected (Decoded video output from vhs-decode/ld-decode/cvbs-decode)


## Capture

Capture VBI via `BT8x8`, `SAA7131`, `CX88` Based Chips :

    teletext record -d /dev/vbi0 > capture.vbi

Or 

Capture full RF data [CXADC](https://github.com/happycube/cxadc-linux3#readme) & [DomesDayDuplicator (DdD)](https://github.com/harrypm/DomesdayDuplicator)

&

Decode RF or FM RF data to the [TBC format](https://github.com/oyvindln/vhs-decode/wiki/Acronyms-Guide#tbc---time-base-corrected-file-format) with [vhs-decode](https://github.com/oyvindln/vhs-decode#readme) / [ld-decode](https://github.com/happycube/ld-decode/wiki) / [cvbs-decode](https://github.com/oyvindln/vhs-decode/wiki/CVBS-Composite-Decode)

## Deconvolving

Deconvolve a conventional VBI area only capture:

    teletext deconvolve capture.vbi > stream.t42

Deconvolve a full-frame TBC file:

    teletext deconvolve -c ddd-tbc INPUT.tbc
### Status elements
While deconvolving some status elements are shown

    959392L [13:49, 1156.75L/s, R:44%, M:|▅▁▁  ██|]

* **959392L** The amount of VBI lines already processed
* **13:49** The time in minutes and seconds since the deconvolve started
* **1156.75L/s** The amount of VBI lines processed within a second. The more the faster the deconvolve is finished. It seems to include non-teletext lines as well, as with fever lines used for teletext the amount increases.
* **R:44%** Amount of VBI lines rejected. This counts for lines in the VBI, that are not detected as teletext. The less lines are used for teletext the higher the amount is.
* **M:|▅▁▁  ██|** I have no idea. Needs to be documented.

## Reading

View teletext data inside a TBC with:

    teletext vbiview -c ddd-tbc INPUT.tbc

Examine the headers to find services on the tape:

    teletext filter -r 0 stream.t42

Split capture into services:

    teletext filter --start <N> --stop <N> stream.t42 > stream-1.t42

Display all copies of a page in a stream:

    teletext filter stream.t42 -p 100

Squash duplicate subpages, which reduces errors:

    teletext squash stream.t42 > output.t42

## Exporting

Generate HTML pages from a stream:

    teletext html output/ stream.t42 

Interactively view the pages in a t42 stream:

    teletext service stream.t42 | teletext interactive

In the interactive viewer you can type page numbers, or '.' for hold.

# History 

This is the second rewrite of the original software. The old versions are
still available in the `v1` and `v2` branches of this repo, or from the
releases page.

## 2023 

- OpenCL Support 30.03.2023 

# Recovered Data Examples

You can see collections of pages recovered with this software at:

- [HTML Archive 1](https://al.zerostem.io/~al/teletext/)

- [HTML Archive 2 - Teletext Archive (Successor of Teletext Archaeologist)](https://www.teletextarchive.com)

- [HTML Archive 3 - Teletext Archaeologist](http://archive.teletextarchaeologist.org)

- [Teletext Art Archive](http://archive.teletextart.co.uk/)