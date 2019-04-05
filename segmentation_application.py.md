## Segmentation Application Class

### What do I know?

 * Segmentation Application inherits from BaseApplication
      * BaseApplication has instance variables
           * REQUIRED_CONFIG_SECTION - defines name of customized configuration file section
           * SUPPORTED_PHASES - defines the supported phases to be TRAIN, INFER, and EVAL
           * _action - by default set to TRAIN
           * is_validation - do not know the purpose of this variable yet

| Instance Variable | Default Value | Perceived Purpose|
|-------------------|---------------|------------------|
|REQUIRED_CONFIG_SECTION | None | defines name of customized configuration file section|
|SUPPORTED_PHASES | {TRAIN, INFER, EVAL} | Suggests the types of things we can run on our data|
|_action | TRAIN| Sets the default mode of operating to be TRAIN|