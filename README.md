# Fashion-MNIST-CNN-Classifier
This project trains a Convolutional Neural Network (CNN) to classify images from the Fashion-MNIST dataset, a modern alternative to MNIST containing 70,000 grayscale images of clothing items such as shoes, shirts, bags, dresses, and coats.

# Main file:
 Fashion_MNIST_CNN_final.ipynb

# Dataset:
https://kaggle.com/datasets/zalando-research/fashionmnist

# Install core libraries:
pip install tensorflow keras numpy matplotlib seaborn jupyter


# 🧵 Dataset – Fashion-MNIST
# Fashion-MNIST details:
   - 70,000 images total
       * 60,000 train
       * 10,000 test
   - 28x28 pixels, grayscale
   - 10 classes:
       0: T-shirt/top
       1: Trouser
       2: Pullover
       3: Dress
       4: Coat
       5: Sandal
       6: Shirt
       7: Sneaker
       8: Bag
       9: Ankle boot

 In the notebook, the dataset is typically loaded directly via Keras:
   from tensorflow.keras.datasets import fashion_mnist
   (no manual download required if using the Keras loader)


# 🚀 What the Code Does
# ---------------------
 Inside Fashion_MNIST_CNN_final.ipynb, the pipeline is:

# 1) Load data:
    - Download Fashion-MNIST (train + test)
    - Split into training, validation, and test sets (if applicable)

# 2) Preprocess:
    - Normalize pixel values to [0, 1]
    - Reshape images to (28, 28, 1) for CNN input

# 3) Build CNN:
    - Convolution + pooling layers
    - Optional dropout for regularization
    - Dense layers
    - Softmax output over 10 classes

# 4) Train:
    - Loss: sparse_categorical_crossentropy
    - Optimizer: Adam 
    - Metric: accuracy

# 5) Evaluate:
    - Compute test accuracy
    - Plot training/validation accuracy and loss
    - Optionally show predictions on sample images


#  Results
For epochs=50, batch_size = 20, validation_split=0.2
Testing accuracy: 88%
# With a deeper architecture or tuning, >94% test accuracy is achievable.


