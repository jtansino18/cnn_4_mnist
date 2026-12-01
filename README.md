# cnn_4_mnist
A convolutional neural network for binary classification of x-ray images from the pnemoniamnist data set.

Utilizing center-cropped, grey-scale, 28x28 images (28 x 28 x 1), data are converted to PyTorch tensors and wrapped into PyTorch data loaders, where training data is shuffled. Training data represents 80% of the data, validation 10%, and testing another 10%.

The model architecture is defined as a binary classifier (non-pneumonia vs pneumonia), with 10 output channels, a kernel size of 3x3, a padding of 1, with MaxPooling = 2 to produce 10 feature maps of 14 x 14 size(10 x 14 x 14, 1) where pooling by a 2x2 kernel reduces the feature map size by half.

This model is compiled with a BCEWithLogitsLoss, where sigmoid converts the logits output into a probability between 0 and 1, where BCE calculates the error. an Adam optimizer is used to adjust that error.

Across 5 iterations, the data is trained and validated, where loss hovered around 0.10 (with a subtle decrease of ~0.02 across epochs, with a training accuracy of about 95%. The evaluation set hovered around the same values of loss = ~0.10, accuracy = ~0.95.

Finally, the model is evaluated through the test set, where a loss of ~0.52 and accuracy of ~0.84 is realized. 

The number of output channels was manipulated, from 10 to 5 via (reduce_channels) which resulted in training/evaluation data which through epoch 1 had much lower accuracy and higher loss (acc = 0.76, loss = 0.5 for training) but quickly improved back to ~95% accuracy. For the test set, loss was slightly reduced to ~0.44, while accuracy hovered at ~0.84. 

This revision was reverted, and conv1_hidden_layers remains as 10.
