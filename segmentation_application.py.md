## Segmentation Application Class

### What do I know?

 * Segmentation Application inherits from BaseApplication
      * BaseApplication has instance variables


        | Instance Variable | Default Value | Perceived Purpose|
        |-------------------|---------------|------------------|
        | REQUIRED_CONFIG_SECTION | None | defines name of customized configuration file section |
        | SUPPORTED_PHASES | {TRAIN, INFER, EVAL} | Suggests the types of things we can run on our data |
        | _action | TRAIN | The current action of the network (either train, inference, or evaluation |
        | is_validation| None | TF placeholders for switching network on the fly? |
        | readers | None | input of the network | 
        | sampler | None | input of the network | 
        | net | None | training the network | 
        | optimiser | None | training the network | 
        | gradient_op | None | interpret network output | 
        | output_decoder | None | interpret network output | 
        | gradients_collector | None | interpret network output | 