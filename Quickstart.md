
In neuralib, the main components are the NeuralNetwork, the Activation function, and the data.

# Setup
To start, make sure to add it to your project and use it.

Run in your shell:
```bash
cargo add neuralib
```

And add this line into your rust file:
```rust
use neuralib::{network::NeuralNetwork, activation::Activation, training::DataValue};
```

# A simple network

Now, create a simple neural network.
In this example, we will have 2 input, 2 hidden, and 1 output layer:
```rust
let mut network = NeuralNetwork::new(&[2, 2, 1], vec![Activation::Sigmoid, Activation::Sigmoid]).unwrap();
```

# Supplying data
We will be using this network to perform the xor operation. 

Now, create the data. The syntax is kind of clunky right now but should be improved in the future:
```rust
let data: Vec<DataValue> = vec![DataValue{input: vec![0.0, 0.0], expected_output: vec![0.0]}, DataValue{input: vec![1.0, 0.0], expected_output: vec![1.0]}, DataValue{input: vec![0.0, 1.0], expected_output: vec![1.0]}, DataValue{input: vec![1.0, 1.0], expected_output: vec![0.0]}];
```

# Training the network
Now it's time to train the network on the data. To do this, we will use the `learn` method.
In this example, we use a learn rate of 0.5.

```rust
network.learn(&data, 0.5);
```
This would be considered one epoch

## More training
This is great but we want to train until it's good enough. For this, we can use code like the following.
This shouldn't take too long on modern computers (but know that it is random):

```rust
let mut loss = 1.0;
while loss > 0.00001 {
  network.learn(&data, 0.5);
  loss = network.loss(&data).unwrap();
  println!("Loss: {}", loss);
}
```

# Using the network
Now that we've trained our network, how can we actually use it?
Well, it's quite simple. We just have to use the `activate` method

```rust
network.activate(&[0.0, 0.0]) // Should return Ok([0.0])
network.activate(&[1.0, 0.0]) // Should return Ok([1.0])
network.activate(&[0.0, 1.0]) // Should return Ok([1.0])
network.activate(&[1.0, 1.0]) // Should return Ok([0.0])
```

If this returns the correct values, then you're all set.

For more, head over to [advanced concepts](https://github.com/Jacoblightning/neuralib/wiki/Advanced-Concepts).