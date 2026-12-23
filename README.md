# Face detection with YOLOv8

I fine-tuned YOLOv8m to find faces in photos of people looking at the camera, then ran it on a live webcam feed.

After 100 epochs the model reached **0.995 mAP@50** and **0.834 mAP@50–95**. Those scores come from only **6 validation images**, and the saved training cache lists only 65 training images, so they say little about how it handles other photos. [Per-epoch results](runs/detect/train/results.csv)

![Predicted face boxes on the validation images.](runs/detect/train/val_batch0_pred.jpg)

## Run it

```bash
pip install -r requirements.txt
```

**Detect faces with your webcam.** Download `best.pt` from [Google Drive](https://drive.google.com/drive/folders/1CvLAQ_0FusEeQwqocd2cYdS8ZmmRFrLC?usp=drive_link) into the repository root, then run:

```bash
python test.py
```

It uses the default camera and shows detections above 0.5 confidence.

**Train it again.** Download the [training images](https://drive.google.com/drive/folders/1jeqxCC95rG7J1vWiObhJ0hf9MYhnnP70?usp=drive_link) into `train/images/`, and change the `train` and `val` paths in `data.yaml` to match your computer. Then run:

```bash
python train.py
```

The batch size, image size, and epoch count are set inside `train.py`.

## Files

- `images.py` downloads photos from Bing to build a dataset.
- `train/` and `val/` hold the labels, plus the six validation images.
- `runs/detect/train/` has the training curves, confusion matrix, and sample predictions.
- `data.yaml` lists a second class, `w`, which has no labeled examples.
