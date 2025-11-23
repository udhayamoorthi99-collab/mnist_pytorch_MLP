**MNIST Handwritten Digit Classification (PyTorch MLP)**



**Project Overview :**

&nbsp;	This project trains a **Multi-Layer Perceptron (MLP)** neural network using **PyTorch** to 	classify handwritten digits from the MNIST dataset (0–9).



&nbsp;	It is designed to serve as:

&nbsp;		A complete end-to-end deep learning workflow

&nbsp;		A clean portfolio project for Data Science / ML roles



&nbsp;	You implemented everything from scratch:

&nbsp;		Dataset loading

&nbsp;		DataLoader

&nbsp;		Model architecture

&nbsp;		Training loop

&nbsp;		Evaluation loop

&nbsp;		Visualization

&nbsp;		Model saving

&nbsp;	Achieved ~97.44% test accuracy on a simple MLP.



**Model Architecture**



&nbsp;	Input:

&nbsp;		28 × 28 grayscale image → flattened to 784 features



&nbsp;	Layers:

&nbsp;		Layer	Dimensions	Activation

&nbsp;		Linear	784 → 256	ReLU

&nbsp;		Linear	256 → 128	ReLU

&nbsp;		Linear	128 → 10	Logits (for CrossEntropyLoss)



&nbsp;	**Optimizer: Adam (lr = 1e-3)**

	**Loss: CrossEntropyLoss**

	**Batch Size: 64**

	**Epochs: 4** 



**Training Results (Your Actual Output):**



&nbsp;	Your training accuracy \& test accuracy per epoch:



&nbsp;	Epoch	Train Acc	Test Acc

&nbsp;	1	93.03%		96.11%

&nbsp;	2	97.11%		97.23%

&nbsp;	3	97.85%		97.34%

&nbsp;	**4	98.33%		97.44%**



&nbsp;	**Final Test Accuracy  : ~97.44%**













