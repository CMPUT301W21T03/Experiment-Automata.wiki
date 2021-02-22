# Final Result for Part 2

## Formula Proposed (2 * number of hours expected) + risk_level(-1(easy), 0(medium), 10(hard)) -- Haven't applied yet will when we meet again 

### View-Current-Published-Experiments-Story #23
Rationale:
The current user might wish to view all active experiments. Here the current user will be to see experiments that they might not have been subscribed to. The goal of this is that users are able to discover new experiments that they may want to collect data for.

Story Points:
NaN -> Here a list needs to be maintained in the DB so we would serialize a class that contains this information to upload it to firebase. I don't expect it will take more 3 hours.

Risk Level:
NaN -> The chance of us not completing this is low, Just because it is a simple thing outside of the serialization. Perhaps it could be done by a library(?)

### View-Current-User-Experiments-Story #22
Rationale:
We need someway to view the current set experiments published by the current user. This is to allow the current user to see the data and experiment they might have unsubscribed or to monitor experiment posts that have been made for their experiments and so on.

Story Points:
NaN -> I don't anticipate this to take an more than 1 or 2 hours. It might require us to maintain a list but since that will be done already for subscriptions it shouldn't very long to set up.

Risk Level:
NaN -> The chance of us not finishing this story is low, since it all it needs from us is the upkeep of a list and the display of that list.

### Unpublish-Users-Story #20
Rationale:
We need to be able to remove experiments from the DB we have set up. So the goal is to remove the selected experiment from the DB.

Story Points:
NaN -> Shouldn't be too hard to have set up about an hour at most.

Risk Level:
NaN -> Since this is a must I don't anticipate this being not being done so the risk is low.

### Publish-Users-Story #19
Rationale:
Send user story to DB that was created using the make-experiment story.

Story Points:
NaN -> Not hard, just need to find a way to do this. Shouldn't take more than 1 hour.

Risk Level:
NaN -> Low, this will get done no matter as it is a must have for the customer.

### Delete-Users-Story #18
Rationale:
We need to able to remove users and their posts from the application. This is not a requirement of the customer, but is something that can be anticipated so this is more a should have requirement. When a user is removed we would have all posts associated with them as deleted and if the same user comes back they would be given a new user id that might be linked to the old they used when first starting the app.

Story Points:
NaN -> This might take around 6 hours to complete because it require looking through all things associated with a single user.

Risk Level:
NaN -> Since this is not a customer requirement I expect this to take about the risk of not completing this feature to be relatively high.

### Make-QR-Story #17
Rationale:
The customer has asked that we make the ability to attach QR codes to an experiment. To do this we have to provide someway to link experiment to a QR code. Here we make QR codes that can be attacked to an experiment, so that they can be searched for and displayed to the customer when presenting QR codes to the app.

Story Points:
NaN -> This might be a pain since we need to set up a way to generate QR codes and this cannot be done natively in android. I would say this would take about 9 hours to set up and have work.

Risk Level:
NaN -> Since a library might cause problem depending on the versions and not all team member might have accesses to the libraries which might cause problems. Risk here is pretty high.

### Make-Location-Story #16
Rationale:
We need to be able to get locations from the either the device or the user as coordinates. If the user has the devices locations services turned off then we need to be able to warn them of that and ask how they want the location data gathered. If the user wants to use a custom location not associated with where they currently are then we need to provide a map/textbox that let input coordinates directly.

Story Points:
NaN -> Since google provides a map API widget and many other application use those things, I don't expect the this to take more than 3 - 4 hours to fully set up and integrate. Difficulty will come with testing, which will be difficult if we decide to go the textbox route.

Risk Level:
NaN -> Since this something that is somewhat simple to implement and set up with the only real difficulty being testing, I'd argue the chance of us having not completed this to be low.

### Make-User-Story #15
Rationale:
Since each person using the app must have an account associated with them while they are using the application. When they lunch the application the a unique identifier is applied to them until the user supplies information about themselves to the app and thus then changed into whatever they supply. Here all that will happen is that we make unique account for the user before they've officially provided that information to us.

Notes: this of course means we need some ID that is traceable to person from that device. Might be done through android device ID.

Story Points:
NaN -> I expect this not to take longer 3 or 4 hours.

Risk Level:
NaN -> I don't think they'll big chance of us not finishing

### Subscriptions-Story #14
Rationale:
The goal here to show a list of the experiments our current experimenter has the ability to participate in, including those that the current owner has made. Here we must also give the ability for each experimenter to leave the experiments that they are subscribed to so we're giving them that ability here where they can see all of the subscriptions that have been made.

Story Points:
NaN -> I don't think class is intensive it should take no more than 3 hours so I would give it med score

Risk Level:
NaN -> I don't think this will have a massive chance of failing because we would all have had some practice doing something like this A1

### Subscribe-Story #13
Rationale:
Allow the user to subscribe to add experiments that they wish to subscribe to. If the user makes an experiment they are initially subscribed to that experiment itself. Allowing those users that are subscribed to it participate in the experiment that the user subscribed to. For example I wish to participate in the "rain" experiment, once I subscribe I can now participate in it.

Story Points:
NaN -> This will likely just mean maintaining a list inside of users that contain the experiment they each belong too. I don't think this will be too big at about an 1-3 hours of work at most.

Risk Level:
NaN -> This risk of making a mistake here is low since it is easy to see if something has gone wrong when a user decides to subscribe.

### Make-User-Story #12
Rationale:
Since we need users to use out applications and that is the demand of the customer, we need a way to make users. The goal is to make a user in such a way where the primary key is the user-name that we generate using something like the UUID class that is in built in the Java libraries. Here we also need to set the permissions as they are required by the customer, for example we cannot a crowed experimenter do the same things as the head/owner of the experiment.

Story Points:
NaN -> I don't think this class will take more than an 1 or 2 hours to make. I anticipate most of the difficulties that will come up will be from Firebase and how it will be set up.

Risk Level:
NaN -> If Firebase is not set up correctly then we would not be able to test some the functionality so I would argue that this class a high-ish risk associated with it

### Add-Experiment-Story #11
Rationale:
Allow the user to make new experiments. The user will need the to provide information about the experiment that they wish to add while also setting the experiment type, because we can have a number of different experiments we need to be as flexible as possible with the kind of information that can be placed.

Story Points:
NaN -> I think class will take about 2 to 3 hours. I don't anticipate many difficulties here because we can use a factory to generate the class that need to be made.

Risk Level:
NaN -> Because a lot can go wrong if there is a mistake here I would give this class a "high" risk level.

### Edit-Post-Story #10
Rationale:
If a comment is made about an experiment we want to have the maker of that post to make changes to the post this includes the deletion of the post in general. The make of the experiment might also want to make comments and discuss the current experiment with some of the crowed-experimenters about the experiment in general.

Story Points:
NaN -> I don't think this story class will require more than one or two hours so I give it a low point.

Risk Level:
NaN -> I don't this story provides any more risk than the make story

### Add-Post-Story #9
Rationale:
To make a comment on a current experiment as per requirement of the customer. For an existing experiment this story describes how experimenters are to make comments on a current experiment that they are able to see. Since not all experiments can be viewed by all users, comments are only allowed for the experiments that can currently view them.

Story Points:
NaN -> I don't think this will take more than 1 or 2 hours. It doesn't appear too difficult to make or set up.

Risk Level:
NaN -> Medium it doesn't appear that it would be something that might be missing.

### Edit-Experiment-Story #8
Rational:
To allow the user to make changes to the current experiment that has been made. The reason this is it's own story is because with each experiment some fields may or may not stay the same, this means it would ineffective for us to force the user to remake the experiment for a simple edit.

This story will allow for each user to make changes to a single or many attributes of the experiment keeping all other attributes the same. For example say an experiment had a location be we wanted to change the QR code then all we would need to do is to change the QR code hit save and done, there would be no need to change the location attribute.

Story Points:
NaN -> This story can be very large with more than 1 fragment being associated with it as a consequence this class can take about 3-4 hours to complete.

Risk Level:
NaN -> I would say high because it is on the core requirements as needed by the customer.

### Login-Story #7
Rationale:
Allow the user to login into the application giving them the ability to see and subscribe to experiments in a way that allows them to come back and see them

Handle error that might appear with regards to the login process. This can include failure to establish connection with the DB system chosen for this project. If the user is not found in the DB system then it up to this story to inform them of that.

Handle the needed input for login, so here we would be keeping track of bad input and failure to login attempts. Giving the application the ability enforce a security policy if needed.

Estimated Size in Story Points:
NaN -> I would argue this would take no more than 1 or 2 hours depending on how strictly we apply security policies.

Risk Level:
Colored -> NaN(Set up done through git label)