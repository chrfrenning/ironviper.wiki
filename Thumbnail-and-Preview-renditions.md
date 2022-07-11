I'm starting some notes on thumbnail and preview sizes here, mostly to remember and keep adjusting this as the project goes on.

|Pregenerated sizes|||
|---|---|---|
|4K|3840x2160|Serves as the base for other sizes|
|iPhone (Xs Max)|2688x1242|Assuming users will rotate screen to see landscape images|
|HD|1920x1080|Primary candidate for full-screen previews|
|Flow Grid|?x400|Constant height for flow-grid layouts|
|Column Grid|400x?|Constant width for column-grid layouts|
|Grid|200x200|For dense grid renderings|
|Square|100x100 + crop|Takes middle of picture for square crop for very dense layouts, needs AI based crop for good results|

[http://iosres.com/](http://iosres.com/) is a useful resource for designing for and adapting to iPhone.


### ImageMagick convert strings

Create circular cropped transparent PNG:
```
convert ../jpeg-test-files/julia-autorot.JPG -auto-orient -thumbnail 100x100^ -gravity center -extent 100x100  \( +clone -threshold -1 -negate -fill white -draw "circle 50,50 50,0" \) -alpha off -compose copy_opacity -composite circle.png
```