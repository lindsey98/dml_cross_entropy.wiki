Welcome to the dml_cross_entropy wiki!

1. If you encounter "Assertion index >= -sizes[i] && index < sizes[i] && "index out of bounds" failed.", it is possible that the training class labels are not contiguous integers, some classes are missing in training set, it can be fixed by creating a class-unique class dictionary. 