# Introduction
Project **Core** contains the x64 Neural Network logic. The project consists of three classes: NeuralNetwork, Layer and NeuralNetworkWrapper. The Core is tested by the **CoreUnitTest** project.

# Core
## NeuralNetwork
### Description
Some description
### Fields
#### int* layer
#### int layersLength
#### std::vector<Layer> layers;
#### HANDLE outHandle
### Methods
#### TrainNetwork
#### FeedForward
#### BackPropagate
#### GetLayer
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
