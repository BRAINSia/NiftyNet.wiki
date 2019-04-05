## Segmentation Application Class

### What do I know?

 * Segmentation Application inherits from BaseApplication

      * BaseApplication has instance variables

        | Instance Variable | Default Value | Perceived Purpose|
        |-------------------|---------------|------------------|
        | REQUIRED_CONFIG_SECTION | None | defines name of customized configuration file section |
        | SUPPORTED_PHASES | {TRAIN, INFER, EVAL} | Suggests the types of things we can run on our data |
        | _action | TRAIN | The current action of the network (either train, inference, or evaluation)|
        | is_validation| None | Allows switching between validation and training (which are mutually exclusive) |
        | readers | None | Defines how to read data| 
        | sampler | None | Uses readers as input to generate sequences of ImageWindow that will be fed into the networks | 
        | net | None | training the network | 
        | optimiser | None | training the network | 
        | gradient_op | None | interpret network output | 
        | output_decoder | None | interpret network output | 
        | gradients_collector | None | interpret network output | 

        * BaseApplication requires the following functions to be implemented

            * initialize_dataset_loader
            * initialize_sampler
            * initialise_network
            * connect_data_and_network
            * interpret_output
        
        * SegmentationApplication also adds its own instance variables

        | Instance Variable | Default Value | Perceived Purpose|
        |-------------------|---------------|------------------|
        | net_param | Set by parameter | 