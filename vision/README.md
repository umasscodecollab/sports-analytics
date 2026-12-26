# Vision

This folder is for finding players and the ball in basketball videos.

## Week 1: first YOLO test

I ran YOLO, a ready-made object detection model, on two short basketball clips. It draws a box around each person and ball it finds.

- **Notebook:** `notebooks/week1_yolo_test.ipynb` (open it in Google Colab with a GPU and upload your clips as `clip.mp4` and `clip2.mp4`)
- **Model:** `yolo26s.pt`
- **Clips:** TrackID3x3 dataset (CC BY 4.0), https://github.com/open-starlab/TrackID3x3
- **Result videos:** https://drive.google.com/drive/folders/1k6RTruDGgNFPHdYvs2B2eAKIS_ao8iBD?usp=sharing
- **What I found:** the model often misses the ball. A larger image size was slower and gave about the same result.
