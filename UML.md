[View full image](https://raw.githubusercontent.com/CMPUT301W21T03/Experiment-Automata/main/doc/uml/UML.png)
![](https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/uml/UML.png)

## List of Classes
- Experimenter (_Note:_ we plan on hashing each Experiment with an integer to easily access them). 
- Subscription 
- Question
- Reply
- QuestionController
- Experiment (_Abstract_) 
- ___Experiment (for each of the 4 experiment types)
- StatSummary (_Note:_ For each of the experiments, we plan on calling methods in StatSummary in order to get their stats) 
- Trial (_Abstract_)
- ___Trial (for each of the 4 trial types)
- QRCode
- QRCodeGenerator
- QRCodeReader
- Location
- ContactInformtion
- SearchController

## Interfaces
Graph

## Enums
- ExperimentType
