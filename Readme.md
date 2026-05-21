PAVAN KALYAN N

PES1PG25CS048

Fashion MNIST CNN (From Scratch)

This project is about building a Convolutional Neural Network (CNN) completely from scratch using NumPy. The main idea behind doing this was to understand how CNNs actually work internally instead of just using ready-made libraries like TensorFlow or PyTorch.

The model is trained on the Fashion MNIST dataset, which contains 28x28 grayscale images of different clothing items such as T-shirts, shoes, bags, etc. The task is to classify each image into one of the 10 categories.

In this implementation, I have manually coded all the important parts of a CNN, including:

\- Convolution layer for feature extraction

\- ReLU activation function

\- Max pooling layer to reduce size

\- Flatten layer to convert data into vector form

\- Fully connected layer for final classification

\- Forward pass to make predictions

\- Backward pass (backpropagation) to update weights

The model is trained using gradient descent, where it learns from its mistakes and improves its predictions over time.

How to run the code:

1\. Install the required libraries:

`   `pip install numpy keras

2\. Run the main file:

`   `python CNN.ipynb

During training, the loss is printed so you can see how the model is learning. After training, the model can predict the class of unseen images.

Overall, this project helped me understand how convolution, pooling, and backpropagation actually work together inside a CNN, and how models learn patterns from image data.
