# Custom QR Code Format
Experiment Automata uses a custom QR code content format to represent experiments, trials and trial results. The Experiment Automata QR codes contain strings that are split into fields. Content is packed into a string for ease of integration with [zxing](https://github.com/zxing/zxing) and [zxing embedded](https://github.com/journeyapps/zxing-android-embedded).

## Current Custom QR Format Specification
This is the current specification for QR codes as they are currently implemented in the project. It currently only represents an Experiment. Currently UUID is always set to the constant String "*FRAGMENT_CURRENT_FRAGMENT-ID*" since the calling activity currently represents the experiment ID as a constant. As such the UUID character offset length wont match the specification.
Description | Content | Character offset
------------ | ------------- | -------------
Automata header | "ATMA" | 0-3
Content UUID | UUID | 4-40

## Future Custom QR Format Specification
This is the planned specification for future updates. This format is subject to change.
Type Case | Description | Content | Character offset 
------------ | ------------ | ------------- | -------------
 All | Automata header | "ATMA" | 0-3
 All | Experiment UUID | UUID | 4-40 (l:36)
 All | Type specifier | 'e','t','b','c' | 41
 b | Binomial result | '1','0' | 42
 b,c,n  | Count Result | int | 42
 m | Measurement Result | float | 42 

#### Types
Type Representation | Description
------------ | ------------
e | Experiment Only 
m | Measurement Trial Record
b | Binomial Trial Record
c | Count Trial Record
n | Natural Trial Record

