#Overview

[Kusukin](http://kusuk.in/) is an engine for education websites developed by [Rosalila Studio](http://rosalilastudio.com/). Right now we're working with Coral.hn and [Guco](http://f1lander.github.io/WirritosLearnCode/roboMision.html). Our first release will be a full code course for children. Coral will provide the overall logistics, [Guco](http://f1lander.github.io/WirritosLearnCode/roboMision.html) a Javascript interactive game (that is currently migrating to [Phaser](http://phaser.io/), a powerful Javascript game engine) and [Kusukin](http://kusuk.in/) the course engine. We plan to make the first release by the beginning of April. At that time, we intend to have a full functioning API for Guco's javascript game and Coral's mobile app. The faster we have something working, the faster the mobile app and javascript developers will be able to test it and integrate it.

Integrating work from different teams the first time is usually a dangerous task. That's why we broke down the entire project to the first, minimal and more important functions that [Guco](http://f1lander.github.io/WirritosLearnCode/roboMision.html) and Coral will need from [Kusukin](http://kusuk.in/). And the result was the the following:

* Guco: Store and retrieve data for each user. This will be used to store the current progress, preferences etc...

* Guco: Unlock achievements. The achievements will be defined in the Kusukin platform.

* Coral's mobile app: Obtain a list of all achievements unlocked by a given user.

The following features are planned to be developed after the first integration:

* Leaderboards or Rankings

* Feedback ("Did you like this course?", "Rate this course" etc...)

#Useful links

* [[API methods description|API Methods]]

* A small game made with [Phaser](http://phaser.io/) (same engine Guco's remake is using) that demonstrates the how the engine will work.
  * [Live game](http://rosalila.github.io/KusukinQuizExample/)
  * [Source code](https://github.com/Rosalila/KusukinQuizExample/blob/master/index.html). See the api calls used in that game: [get_progress](https://github.com/Rosalila/KusukinQuizExample/blob/master/index.html#L109), [unlock_achievement](https://github.com/Rosalila/KusukinQuizExample/blob/master/index.html#L180) and [save_progress](https://github.com/Rosalila/KusukinQuizExample/blob/master/index.html#L192)