# Computer Vision Homework

This repository contains homework assignments and notebooks for the Computer Vision course. It primarily features a digit classifier implementation using neural networks.


## Assignment Details

**Goal:** Write a notebook that processes a directory of images containing handwritten numbers on A4 paper. The paper might be at an angle or slanted, identifying digits from top to bottom.

**Processing Pipeline:**
1.  **Preprocessing:** Load the image, resize to a manageable size, and convert to grayscale.
2.  **Edge Detection:** Detect edges using the Canny edge detector.
3.  **Line Detection:** Find edges of the paper using the Hough line detector (looking for four long straight lines).
4.  **Corner Detection:** Calculate intersections of lines to find the paper's corners (handling 4 lines intersecting at 6 points).
5.  **Perspective Rectification:** Apply a geometric transformation to straighten the view of the paper using the consecutive corners.
6.  **Segmentation:** Binarize the image and find connected components. *Note: Uneven illumination may need to be handled.*
7.  **Extraction:** Cut square bounding boxes around each connected component.
8.  **Classification:** Resize each extracted digit to 28x28 and classify using a Convolutional Neural Network (ConvNet) trained on the MNIST dataset.

### Notebooks
Located in `notebooks/`:
- **`digit_classifier.ipynb`**: Implements a digit classification model using Keras and TensorFlow. It includes data loading (using `natsort`), preprocessing with `scikit-image` (transforms, filtering, morphology), and visualization with `matplotlib`.

### Data
Located in `data/`:
- `homework_images_vol_1/`: Image dataset volume 1.
- `homework_images_vol_2/`: Image dataset volume 2.

### Documentation
Located in `docs/`:
- `homework_description.pptx`: Presentation describing the homework assignment and requirements.

## Setup

1.  **Clone the repository.**
2.  **Create a virtual environment (optional but recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

Launch Jupyter Notebook to run the experiments:

```bash
jupyter notebook notebooks/
```
