## Segmentation Application Class

### What do I know?

 * Segmentation Application inherits from BaseApplication
      * BaseApplication has instance variables


        | Instance Variable | Default Value | Perceived Purpose|
        |-------------------|---------------|------------------|
        | REQUIRED_CONFIG_SECTION | None | defines name of customized configuration file section |
        | SUPPORTED_PHASES | {TRAIN, INFER, EVAL} | Suggests the types of things we can run on our data |
        | _action | TRAIN | Sets the default mode of operating to be TRAIN |
        | is_validation| None | TF placeholders for switching network on the fly? |