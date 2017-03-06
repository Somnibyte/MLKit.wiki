⚠️️ MLKit,currently, only allows for 1 hidden layer.

## Step 1: Initialize a NeuralNet Object 

For this example we will be creating 2 neurons for our input layer, and 1 neuron for our output layer. The bias is created automatically.

```
var net = NeuralNet()

net = net.initializeNet(numberOfInputNeurons: 2, numberOfHiddenLayers: 0, numberOfNeuronsInHiddenLayer: 0, numberOfOutputNeurons: 1)

net.printNet()
```

## Step 2: Configure your NeuralNet Object 

Now that we have initialized a NeuralNet object we will now define our **training set**, **target output**, **max epochs**, **target error**, **learning rate**, **training type (PERCEPTRON, ADALINE, etc...)**, and **activation function**. 

### Our training set for this tutorial (AND logic)
|   |   |Output| 
|:-:|:-:|:-:|
| 0 | 0 | 0|
| 0 | 1 | 0|
| 1 | 0 | 0|
| 1 | 1 | 1|


> Note that the first column of the matrix in `net.trainingSet` represents the bias. 

```
/// NeuralNet Object that will hold our trained network 
var trainedNet = NeuralNet()

net.trainingSet = Matrix<Float>(rows: 4, columns: 3, elements: [1.0, 0.0, 0.0, 1.0, 0.0, 1.0, 1.0, 1.0, 0.0, 1.0, 1.0, 1.0])

net.targetOutputSet = ValueArray<Float>([0.0, 0.0, 0.0, 1.0])

net.maxEpochs = 10

net.targetError = 0.002

net.learningRate = 1.0

net.trainingType = TrainingType.PERCEPTRON

net.activationFuncType = ActivationFunctionType.STEP
```

## Step 3: Train the NeuralNet Object `net variable`

Final step! 

```
trainedNet = try! net.trainNet(network: net)

trainedNet.printNet()

trainedNet.printTrainedNet(network: trainedNet)
```


### Results (from `printTrainedNet` method)

For clarity, bias has been removed manually from this output.

```
---------------WEIGHTS FOR EACH LAYER---------------
 ~ [INPUT LAYER] ~
Neuron # 1 :
Input Weights of Neuron 1: [0.0770094]
Neuron # 2 :
Input Weights of Neuron 2: [0.15904]
Neuron # 3 :
Input Weights of Neuron 3: [0.249566]

 ~ [HIDDEN LAYER] ~

 ~ [OUTPUT LAYER] ~
Neuron # 1 :
Output Weights of Neuron 1: [0.168107]


---------------WEIGHTS FOR EACH LAYER---------------
 ~ [INPUT LAYER] ~
Neuron # 1 :
Input Weights of Neuron 1: [-2.92299]
Neuron # 2 :
Input Weights of Neuron 2: [2.15904]
Neuron # 3 :
Input Weights of Neuron 3: [1.24957]

 ~ [HIDDEN LAYER] ~

 ~ [OUTPUT LAYER] ~
Neuron # 1 :
Output Weights of Neuron 1: [0.168107]


---------------TRAINED NEURAL NETWORK RESULTS---------------
0.0
0.0


NET OUTPUT: 0.0 	
REAL OUTPUT: 0.0 	
ERROR: 0.0 	
------------------------------------
0.0
1.0


NET OUTPUT: 0.0 	
REAL OUTPUT: 0.0 	
ERROR: 0.0 	
------------------------------------
1.0
0.0


NET OUTPUT: 0.0 	
REAL OUTPUT: 0.0 	
ERROR: 0.0 	
------------------------------------
1.0
1.0


NET OUTPUT: 1.0 	
REAL OUTPUT: 1.0 	
ERROR: 0.0 	
------------------------------------
```
