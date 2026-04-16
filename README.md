# Handwritten Digit Recognition using CNN

This research project builds a Convolutional Neural Network (CNN) to recognize handwritten digits (0-9) using the MNIST dataset.

## Project Goal

The main aim is to train a deep learning model that can correctly classify handwritten digit images and provide a simple way for users to test predictions.

## What We Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- MNIST dataset

## Concise Workflow

1. Load MNIST training and testing data.
2. Normalize pixel values to range [0, 1].
3. Reshape images to include channel dimension for CNN input.
4. Visualize sample digit images.
5. Build a CNN with Conv2D, MaxPooling, Flatten, and Dense layers.
6. Compile using Adam optimizer and sparse categorical crossentropy loss.
7. Train the model with validation split.
8. Evaluate on the test set.
9. Plot training and validation accuracy/loss curves.

## Output

- A trained CNN model for digit classification.
- Test evaluation metrics (loss and accuracy).
- Training history plots for accuracy and loss.

## Results

### Test Evaluation

Code used:

```python
# Evaluate the model on the test dataset
loss, accuracy = model.evaluate(x_test, y_test)
print(f"Test Loss: {loss:.4f}")
print(f"Test Accuracy: {accuracy:.4f}")
```

Output:

```text
313/313 ━━━━━━━━━━━━━━━━━━━━ 3s 10ms/step - accuracy: 0.9911 - loss: 0.0406
Test Loss: 0.0406
Test Accuracy: 0.9911
```

This means the model achieved about **99.11% test accuracy** with low test loss, which is strong performance for MNIST.

### Plot Insights

#### 1. Model Accuracy Plot (left)

- Blue line (train): how well the model fits training data.
- Orange line (validation): how well the model generalizes to unseen data.
- Training accuracy rises from about 96% to about 99.7%.
- Validation accuracy stays around 98.6% to 99.3%.
- Both curves remain very close.

Interpretation:

- The model learns effectively.
- No major overfitting is visible.
- Generalization to unseen digits is strong.
- Training behavior is stable.

For MNIST, validation accuracy above 99% is considered strong.

#### 2. Model Loss Plot (right)

- Loss measures prediction error (lower is better).
- Blue = train loss, orange = validation loss.
- Training loss drops from about 0.13 to about 0.008.
- Validation loss stays low around 0.035 to 0.045, with small fluctuations.

Interpretation:

- The model keeps improving through training.
- No clear divergence between train and validation loss.
- No serious overfitting signs.

If validation loss had increased sharply while training loss decreased, that would indicate overfitting, but that behavior is not present here.

## Live Demo (Hugging Face Spaces)

This project is uploaded and hosted on Hugging Face Spaces using Gradio. Users can upload an image and check the model prediction:

https://huggingface.co/spaces/AkramLodi/Handwritten_Digit_Recognition_using_CNN

### Example Interface

![Sample Interface - Digit 6 Prediction](sample_interface_higgingface_spaces.png)

The image above shows an example where a user uploaded a digit 6, and the model correctly predicted it as 6.

## Author

Mohammed Akram
