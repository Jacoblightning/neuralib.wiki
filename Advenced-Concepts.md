# Learning randomly
When training on a large dataset, it can be beneficial to split each epoch up into smaller pieces. This causes each epoch to go faster and can help with some common issues.

This is easy to do with the `learn_randomly` method.
You can see this being used in the example [here](https://github.com/Jacoblightning/neuralib/blob/main/examples/mnist/src/main.rs#L27)

# IDX input
Neuralib currently supports IDX input and I'm planning on adding other methods such as json and HashMaps later.
IDX input can be enabled with enabling the `idx` feature. 

To load an IDX file, call `DataValue::from_data_label_idx` with a reader to the data IDX file, a reader to the labels IDX file and an optional normalization value (all of the values will be divided by this).

You can see this being used in the [examples](https://github.com/Jacoblightning/neuralib/blob/main/examples/mnist/src/main.rs#L8-L15)

# Saving and loading
> [!IMPORTANT]  
> You cannot currently continue training a saved and reloaded model. This feature is planned but having [this](https://github.com/serde-rs/serde/issues/642) completed would significantly improve the completion time.

## Saving a model

To save a model, just call the `save` method on it and pass in a writer.

An example of using this function is [here](https://github.com/Jacoblightning/neuralib/blob/main/examples/mnist/src/main.rs#L39)

## Loading a saved model

Loading a saved model is just as simple. Just use `NeuralNetwork::from_saved`

Here is an example:
```rust
let mut net = NeuralNetwork::from_saved(&File::open("mynetwork.mp").unwrap()).unwrap();
```
