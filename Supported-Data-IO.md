## Network (inference) input
Compusory: moving image and fixed image
Optional: moving label(s) and/or fixed label(s)

## Loss input
Warped moving image and fixed image
Warped moving label(s) and fixed image label(s)

## Data loader - an superset of val / test data
Training data loader requires a union of 'network input' and 'loss input'
Val / test data loader requires a union of 'network input' and 'loss input'

## Training sampling methods
Sampling for multiple labels
Sampling for multiple subjects each with multiple images
(see the Supported Data Loaders)


## Network (inference) output
Opt 1: dense displacement field (DDF), with dense velocity field (DFV) if enabled
Opt 2 (conditional segmentation): warped moving labels 