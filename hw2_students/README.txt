HW2, CV track

Open hw2_cv.ipynb in Colab/Kaggle or a local Jupyter environment with a CUDA GPU.
Install dependencies with: pip install -r requirements_cv.txt
Run all cells from a clean kernel with FAST_MODE = False for final results.
The notebook downloads Oxford-IIIT Pet images and annotations, prepares YOLO labels,
trains/evaluates YOLO26n, performs an image-size ablation, and writes artifacts/.
Data and training runs are generated locally and must not be committed; only artifacts/
and the notebook should be submitted. The source dataset is licensed CC BY-SA 4.0;
see https://www.robots.ox.ac.uk/~vgg/data/pets/.
