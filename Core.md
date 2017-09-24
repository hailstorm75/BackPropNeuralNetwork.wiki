# Introduction
Project **Core** contains the x64 Neural Network logic. The project consists of three classes: NeuralNetwork, Layer and NeuralNetworkWrapper. The Core is tested by the **CoreUnitTest** project.

# Core
## NeuralNetwork
### Description
This is the most important class. It is responsible for managing [layers](##layer). 
### Fields
#### int* layer
A one-dimensional array of integeres which define the size of each layer. 
#### int layersLength
The size of the [layer](####int-layer) array decrimented by one to exclude the input layer. This variable is used to define the size of 
#### std::vector&lt;Layer&gt; layers
#### HANDLE outHandle
### Methods
#### TrainNetwork
Trains the Neural Network a number of given times using given data and expected result.

| Datatype        | Input name | Description |
|-----------------|------------|-------------|
| vector&lt;double*&gt; | inputData  | Training dataset |
| vector&lt;double*&gt; | outputData | Expected results |
| int             | iterations | Times to repeat training |
| bool            | silent     | Output to console |

**Usage:**

```cpp
NeuralNetwork net(new int[netSize] { 3, 14, 1 }, 3);
net.TrainNetwork(trainingData, expectedData, 5000, false);
```
#### FeedForward
Feeds data through the Neural Network by calling each layers FeedForward method. Returns the Neural Network prediction.

| Datatype        | Input name | Description |
|-----------------|------------|-------------|
| double* | inputs | Input dataset |

#### BackPropagate
Back-propagates data through the Neural Network by calling the BackPropOutput method for the last (output) layer and BackPropHidden for the rest.

| Datatype        | Input name | Description |
|-----------------|------------|-------------|
| double* | expected | Expected dataset |

#### GetLayer
Returns [int* layer](####int-layer). Required for unit testing.

## Layer
### Decription
Some description
### Fields
#### double* outputs
#### double* inputs
#### double* weights
#### double* weightsDelta
#### double* gamma
#### double* error
#### int numberOfInputs
#### int numberOfOutputs
### Methods
