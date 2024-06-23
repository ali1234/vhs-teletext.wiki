How to configure various terminals for teletext display.

# Terminals Using TTF fonts

## alacritty

`alacritty -o 'font.normal.family="teletext2.ttf"' -o 'font.size=15' -o 'window.dimensions.columns=43' -o 'window.dimensions.lines=27'`

# Terminals Using PCF Fonts

## urxvt

`urxvt -fg white -bg black -fn teletext -fb teletext -j -ss +sb -sbg -title Teletext +ls -geometry 43x27`
