
## CNN Concept Explanation

### What is Convolution?
Convolution is a process where a small filter (kernel) slides over
the image and detects features like edges, shapes, and textures.
It helps the model learn what patterns are present in the image.

### Why is Pooling Used?
Pooling reduces the size of the feature map after convolution.
This makes the model faster and reduces computation.
It also keeps the most important information and removes unnecessary details.

### Why is ReLU Commonly Used in CNNs?
ReLU converts all negative values to zero and keeps positive values as is.
It adds non-linearity to the model, which helps the CNN learn
complex visual patterns. It is fast and works well in practice.

### Why are CNNs Better than Regular Feed-Forward Networks for Image Data?
A regular neural network treats every pixel as a separate input,
which leads to too many parameters and loses spatial information.
CNNs use convolution to scan local regions of the image,
so they understand the structure and position of features.
This makes CNNs much more efficient and accurate for image tasks.


## Business Use Case Mapping

### Domain: Manufacturing

In manufacturing, products are checked for defects before they are shipped.
Our CNN model detects 4 types of surface defects:
normal, scratch, stain, and dent.

This solution can be used on a production line where a camera
captures images of products automatically.
The CNN model checks each image and classifies it as defective or normal.
Defective products are removed before they reach the customer.

**Benefits:**
- Faster than manual inspection
- Works 24/7 without errors
- Reduces cost of defective products reaching customers