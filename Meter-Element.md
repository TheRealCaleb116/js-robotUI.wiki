# Meter Element:

The meter element dynamically creates a HTML meter object between the given \<div> tags. This element has a large amount of options for configuration. It is recommended you read a little bit of information on <meter> tags in order to use this element to its full potential.

***


`DeclareStraightMeter(Name,DivId,NetworkKey,Orientation,Min,Max,Value,Good,Low,High,MeterStyleId,TextStyleId,CustomText)`

## Arguments:
A detailed explanation of the augments that should be passed when calling to the constructor.
### Name- (String)
* The name used when registering the element in the Element Index - Must Be Unique!
### DivId- (String)
* The Id of the \<div> Tag assigned to the element - Must Be Unique!
### NetworkKey- (string)
* The network key that corresponds to the Element. Make sure this matches the key set in your robot code.
### Orientation- (bool)
* The Orientation of the meter element. True is verticle, False is horizontle.
### Min - (int)
* The Minimum Value possible for the meter. Must be less than the Max
### Max - (int)
* The Maximum Value possible for the meter. Must be greater than the Min
### Value - (int)
* The starting value of the meter. This is the varibles updated by NetworkTables.
### Good - (int)
* Sets the Good color change varibles from the html <Meter> Tag. Look up the tag for proper usage.
### Low- (int)
* Sets the Low color change varibles from the html <Meter> Tag. Look up the tag for proper usage.
### High - (int)
* Sets the High color change varibles from the html <Meter> Tag. Look up the tag for proper usage.
### MeterStyleId - (string)
* The Meter style id is the string of the id that refers to the <Meter> tag. Use this to acsess the styling.
### TextStyleId - (string)
* The Text style id that refers to the text below the meter.
### CustomText - (string)'
* The Custom Text that appears next to the value number.

***

## Styleing
The Meter element has built in styleing for both 