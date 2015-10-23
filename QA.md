## The classes being used from other library code

- Item
- Batch

## The new classes developed for this code base

### DigitalObject is a sub class of generic object

### Page is a sub class of generic object

### PagePart is a sub class of Item

## Proposed new classes

### ControlledCollection is a sub class of Batch and contains attributes and methods relevant to a controlled collection

### UncontrolledCollection is a sub class of Batch and contains attributes and methods relevant to an uncontrolled collection

### XMLItem should a sub class of Item and it is needed to hold methods for evaluating XML files

ImageItem should be a sub class of Item and it is needed to hold methods for evaluating image files

AudioVisualItem should be a sub class of Item and it is needed to hold methods for evaluating audiovisual files
