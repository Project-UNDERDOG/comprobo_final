---
layout: page
title: Ethics
---

At the start of the project, we identified five areas in which our project could have ethical implications. Two of them were related to our original plan to run this project on the robotic dog we've been building for our Principles of Integrated Engineering course, though we pivoted away from this platform to the more consistent Neatos midway through the project. The five areas we identified were:

1. We will have check-ins to ensure that we are making progress towards our goals in both PIE and CompRobo and not pursuing one at the expense of another. We will also ensure as we design for CompRobo we do not completely exclude our PIE teammates who are also going to be impacted by what we design for this project.
2. We have received permission from the PIE teaching team, our PIE teammates, and the person lending us the Zed Mini that this project is acceptable to them, and understand the requests that they have made of us (minimizing additional PIE workload, etc.)
3. We will endeavor to select gestures that are not considered offensive to potential users or observers.
4. We will be using models trained on data sets we do not have explicit access to. These data sets are procured and used by Google and StereoLabs which could very easily be biased. We will investigate the datasets and acknowledge any biases these companies publish about their own data sets and design with that context in mind.
5. We will take measures to prevent the robot from colliding with any people as well as alerting anyone in the vicinity of testing to the potential risks.


These were resolved as follows:

1. Our PIE teammates were happy to make the minor modifications that this project required, and were excited about the possible functionality that this project could add to the robot. They did not express any regret about allowing us to use that robot for our project, even though we ultimately decided not to.
2. We complied with the (very reasonable) requests of those parties, such as limiting additional work for uninvolved teammates, not intertangling both projects together so that one would fail if the other did, and being gentle with the camera and using the lens caps when not in use.
3. Our two gestures, pointing and putting the hands over the head, are near-universal. For pointing, while Wikipedia [notes](https://en.wikipedia.org/wiki/Pointing#Cultural_variations) that "pointing with the left hand is taboo in some cultures" and that in some places "pointing with the index finger is considered rude or disrespectful," neither of these gestures are required for our project to recognize the intent - it looks at the shoulder, elbow, and wrist positions of the right arm, with no concern for hand shape. For the attention gesture, which is any pose with both hands above the head, this signal is used by officials in sports around the world, including American football, cricket, fencing, and others, indicating broad acceptability.
4. We ended up using only the Stereolab Zed's internal models. Unfortunately, StereoLabs does not publish any information about its datasets or possible biases of their models, so we are forced to trust that their models are not significantly biased.
5. As deployed on a Neato, the robot is very slow (0.2m/s), and was closely supervised at all times. During the demo event, which was the only time the robot was run with members of the public in the vicinity, we were easily able to pick the robot up and stop it before it ever came close to (gently) colliding with a bystander.

Overall, we do not believe that any major ethical issues arose during the course of this project. While it's unfortunate that we cannot confirm any biases of the Zed's models, experience does not suggest that this would be a significant issue for our use case.