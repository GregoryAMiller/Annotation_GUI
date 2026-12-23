# Annotation GUI

A small desktop tool for drawing labeled boxes on images and saving them in YOLO format, for training object detection models. It is written in Python with Tkinter and Pillow.

![The tool with two labeled boxes drawn](docs/screenshot.png)

## Run it

```
pip install -r requirements.txt
python annotation_gui.py
```

Choose the folder that holds your images (PNG or JPG). Drag on the image to draw a box, then type its label. To give every box the same label, set `default_label` in `annotation_gui.py`.

**Delete removes the image file from your disk**, so work on a copy of your images.

| Button | What it does |
| --- | --- |
| Go To | Shows the image with the number you typed |
| Previous / Skip | Shows the image before or after this one |
| Delete | Deletes the image on screen from its folder |
| Reset Current Box | Removes the box you just drew |
| Reset Previous Box | Removes the last box; press again for the one before |
| Reset All Boxes | Removes every box |
| Undo Last Label | Goes back one image and deletes its saved label file |
| Confirm | Saves the boxes and shows the next image |

## Output

Confirm writes one text file per image to a `labels` folder in the folder you ran the tool from. Each line is one box: the label, then the box's center x, center y, width and height as fractions of the image size.

```
person 0.479 0.491 0.100 0.378
```

YOLO training expects a class number instead of a name, so replace the names with numbers before you train.
