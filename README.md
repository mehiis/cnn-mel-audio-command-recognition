# cnn-mel-audio-command-recognition

## The dataset
This repository does not contain the audio files or mel-spectograms. In order to use this project, collect your own dataset.  

Create folders with the following structure:  

```text
data/
│
├── audio-samples/
│   ├── train/
│   │   ├── finnish/
│   │   │   ├── train/
│   │   │   │   ├── ylos/
│   │   │   │   ├── alas/
│   │   │   │   ├── vasen/
│   │   │   │   ├── oikea/
│   │   │   │   ├── paalle/
│   │   │   │   └── pysahdy/
│   │   │   ├── test/
│   │   │   └── validation/
│   │   │
│   │   └── english/
│   │       ├── train/
│   │       │   ├── up/
│   │       │   ├── down/
│   │       │   ├── left/
│   │       │   ├── right/
│   │       │   ├── stop/
│   │       │   └── start/
│   │       ├── test/
│   │       └── validation/
│   │
│   ├── test/
│   │   ├── finnish/
│   │   │   ├── train/
│   │   │   ├── test/
│   │   │   └── validation/
│   │   └── english/
│   │       ├── train/
│   │       ├── test/
│   │       └── validation/
│   │
│   └── validation/
│       ├── finnish/
│       │   ├── train/
│       │   ├── test/
│       │   └── validation/
│       └── english/
│           ├── train/
│           ├── test/
│           └── validation/
│
├── audio-wav/
│   └── (SAME BRANCHING AS "audio-samples/")
│
└── image-samples/
    └── (SAME BRANCHING AS "audio-samples/")
```
The test and validation folders must contain exactly the same internal folder structure as train, including both language folders and all corresponding command category folders.

## Developer setup: preparing and loading images

1. Download the shared Google Drive `audio-samples` folder and place it in the repository's `data/` directory. The resulting path should be `data/audio-samples/`, with `train`, `validation`, and `test` folders inside it.
2. From the repository root, open and run all cells in [`3.data-preparation.ipynb`](./3.data-preparation.ipynb). The notebook creates the converted audio in `data/audio-wav/`, and the images in `data/image-samples-original/` and `data/image-samples-augmented/`.
3. Use Keras's `image_dataset_from_directory` to load either the original or augmented images. See [`models/CNN-model.ipynb`](./models/CNN-model.ipynb) for the detailed loading code.
