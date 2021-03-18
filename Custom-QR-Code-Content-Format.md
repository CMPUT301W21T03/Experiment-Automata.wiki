# Custom QR Code Format
Experiment Automata uses a custom QR code content format to represent experiments, trials and trial results. The Experiment Automata QR codes contain strings that are split into fields. Binary representations are not used for ease of integration with [zxing](https://github.com/zxing/zxing) and [zxing embedded](https://github.com/journeyapps/zxing-android-embedded).

## Current Custom QR Format Specification
This is the current specification for QR codes as they are currently implemented in the project. It only currently represents an Experiment.
Description | Content | Character offset
------------ | ------------- | -------------
Automata header | "ATMA" | 0-3
Content UUID | UUID | 4-40

## Future Custom QR Format Specification
This is the planned specification for future updates. This format is subject to change.
Type Case | Description | Content | Character offset 
------------ | ------------ | ------------- | -------------
 All | Automata header | "ATMA" | 0-3
 All | Type specifier | 'e','t','b','c' | 4
 e,t | Content UUID | UUID | 5-41
 b | Binomial result | 't','f' | 5

#### Types
Type Representation | Description
------------ | ------------
e | Experiment
t | Trial
b | Binomial Trial Record
c | Trial Count Record

