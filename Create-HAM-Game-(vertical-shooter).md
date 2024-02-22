Creating games that use the Amiga's HAM mode is a fairly complex endeavour.

Even though the aim of 16Bit Studio is actually to develop for different 16Bit platforms at the same time, I was simply interested in the extent to which a game in HAM mode is possible at all.

The idea of HAM is that there are 16 basic colours from which all others are derived, in that one of the basic colours can always be changed per pixel. The change is always based on the actual visible pixels on the screen. This means that if, for example, an image scrolls out to the left, a pixel with a basic colour can also scroll out of the screen, which means that the reference of the change pixels is lost. This results in fraying at the left edge. In the first step, I will therefore only refer to vertical scrolling.

After starting, select the HAM template:

![StartHam](https://github.com/Iceman1975/16BitStudio/assets/6102969/561a9c07-798a-470d-8392-5862b2830693)



The width is fixed at 320 pixels and cannot be changed. I set the height to 2560 (10 screens). Now you have to upload a map with a width of 320 pixels. The height can theoretically be arbitrary. Of course, the memory of the Amiga is finite, so there is a natural limit here. I have used the map from Air Gallet Japan (89 colours):

![japan](https://github.com/Iceman1975/16BitStudio/assets/6102969/ca51edff-4468-404f-af6b-cccf0d4bfdce)


The following happens when you click on new project:
- the map is cut into 32*32 tiles 
- all tiles are copied together to form one image (among each other)
- the HAM converter now creates a HAM image
- as all tiles are positioned one below the other, each tile starts with a base colour and can later be positioned anywhere in the grid 

The Map and Tiles are shown in the Editor:


![editor_mapImport](https://github.com/Iceman1975/16BitStudio/assets/6102969/5bc363f2-86dc-44ff-a840-d2b2167eb0b8)

As the map is 2560 pixels larger than the uploaded image, you can use copy&paste to fill the lower part. Hold down the left mouse button, select an area and copy it using Control+C:

![copy](https://github.com/Iceman1975/16BitStudio/assets/6102969/324d1810-8a51-4649-9e1b-bebadd1be9dd)


Then click on a tile where you want to copy the area and press Control+V:

![paste](https://github.com/Iceman1975/16BitStudio/assets/6102969/b6780d1b-3765-4486-90fd-8606f3ea6d02)
