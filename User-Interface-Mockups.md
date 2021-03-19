## Hamburger Menu Open
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Hamburger%20Menu%20Open.png" width="300"/>\
Menu that appears when the triple horizontal line button is pressed on the nav bar. Users can access the 3 experiment list pages and their own user profile from this menu. This serves as a "main page" that can be accessed from anywhere in the application to more quickly switch to different experiments.

## My Experiments
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/My%20Experiments.png" width="300"/>\
Lists all the current users experiments. An experiment can be easily published/unpublished by clicking on the eye icon. If the eye is a dark grey and not crossed, the experiment is published. If the eye is a light grey and is crossed, the experiment is unpublished. New experiments can be created by pressing the "+" button in the bottom right corner. The experiment can be viewed by clicking on the experiment. Since the owner of those experiments shown by the definition of this page has to be the current user, we do not display them in this view.

## Subscriptions
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Subscriptions.png" width="300"/>\
Lists all the current user's subscribed experiments. Shows the description, owner, and the status of the experiment (colour-coded).

## Published Experiments
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Published%20Experiments.png" width="300"/>\
Lists all published experiments from all users. Shows the description, owner, and status of the experiment (colour-coded).

## Edit/Add Experiment
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Add%20Experiment.png" width="300"/>\
Dialog appears when a new experiment is created or an existing experiment is modified. Description, the minimum number of trials, trial type, local, location logging and whether new trials are being accepted can all be specified here. Changes take effect after the ok button is pressed. No changes occur if the cancel button is pressed.

## Search Experiments
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Search%20Experiments.png" width="300"/>\
Interface that is used to search through experiments. A search query is performed when the user presses the enter/send button on their keyboard. There is an X that when pressed, deletes the search text that has been typed. If nothing is typed, then no search will occur when the user pressed the enter/send button on their keyboard.

## Discussion
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Discussion.png" width="300"/>\
Discussion page for a particular experiment. Contains questions and answers from users. The + button will add a new question. To answer a question, the user presses the reply button on the specific question.

## Add Question/Answer
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Add%20Question.png" width="300"/>\
Dialog that appears when a question or answer is created.

## View Experiment (Experimenter)
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/View%20Experiment%20(Experimenter).png" width="300"/>\
Page for viewing an experiment as an experimenter. Discussion, QR/bar code generation/scanning, trial locations map view and subscribing are all done from this page. The heart button colour shows if you're subscribed. If subscribed, the colour will be a dark grey like the rest, else, the colour will be a light grey different from the other icon colours. Statistical summaries are also shown on this page. A new trial can be started by the experimenter by pressing on the "+" icon in the bottom right corner.

## View Experiment: Location Warning
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/View%20Experiment_%20Location%20warning.png" width="300"/>\
Warning dialog that appears when an experimenter makes a new trial on an experiment that has location logging enabled. Important for privacy concerns.

## View Experiment (Owner)
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/View%20Experiment%20(Owner).png" width="300"/>\
Page for viewing an experiment as an Owner. This page is a scrollView. Functionality is the same as the Experimenter version except the subscribe button is replaced by a button for editing the experiment (which opens up a dialog) and trials submitted by experimenters are shown in a list at the bottom of the page where the owner can accept/reject submissions with the checkbox.

## View Locations
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/View%20Locations.png" width="300"/>\
Page with a map containing pins where all the trial locations, if location logging is enabled.

## Record Count-Based Trial
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Record%20Count-Based%20Trial.png" width="300"/>\
Page for creating a new count-based trial. When the confirm button is pressed, the trial will be submitted.

## Record Binomial Trial
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Record%20Binomial%20Trial.png" width="300"/>\
Page for creating a new binomial trial. When the confirm button is pressed, the trial will be submitted.

## Record Measurement Trial
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Record%20Measurement%20Trial.png" width="300"/>\
Page for creating a new Measurement Trial. When the confirm button is pressed, the trial will be submitted.

## Record Non-neg Int Count Trial
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Record%20Non-neg%20int%20count%20Trial.png" width="300"/>\
Page for creating a new non-negative integer count trial. When the confirm button is pressed, the trial will be submitted.

## Make QR Code
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Make%20QR%20Code.png" width="300"/>\
Dialog that displays a QR code for sharing an experiment. QR code format is listed [here](https://github.com/CMPUT301W21T03/Experiment-Automata/wiki/Custom-QR-Code-Content-Format).

## Scan QR/Barcode Code
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Scan%20QR%20Code.png" width="300"/>\
Opens the native camera app of the user's phone to take a photo of the QR/Barcode.

## User Profile
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/User%20Profile.png" width="300"/>\
Displays a users profile. Contains their username, email and phone number. The person who owns the profile can edit their own contact information by pressing the edit button.

## Edit Contact Info
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Edit%20Contact%20Info.png" width="300"/>\
Dialog that appears when a person edits their own profile contact info.

# Review Trial

## Binomial
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Binomial%20Trial.png" width="300"/>
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Binomial%20Trial%20loc.png" width="300"/>

Shows the information pertaining to a binomial trial. Shows location pin on a map if location was enabled for the experiment.

## Count Based
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Count%20Based%20Trial%20loc.png" width="300"/>
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/View%20Count-Based%20Trial.png" width="300"/>

Shows the information pertaining to a count based trial. Shows location pin on a map if location was enabled for the experiment.

## Measurement
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Measurement%20Trial.png" width="300"/>
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Measurement%20Trial%20loc.png" width="300"/>

Shows the information pertaining to a measurement trial. Shows location pin on a map if location was enabled for the experiment.

## Non-Negative Integer Count
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Non-neg%20int%20count%20Trial.png" width="300"/>
<img src="https://github.com/CMPUT301W21T03/Experiment-Automata/blob/main/doc/Storyboard/Screens/Review%20Non%20Negative%20Int%20Count%20Loc.png" width="300"/>

Shows the information pertaining to a non-negative integer count trial. Shows location pin on a map if location was enabled for the experiment.
