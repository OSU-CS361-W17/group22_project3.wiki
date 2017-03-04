Card: As a user, I want to be able to distinguish between Civilian ships and Military ships, so that I can play the game more intelligently.
Conversation: 
* Now it only have one kind of ships, what if other ships doesn't have armor?
* We can implement the game such that there is two types of ships, civilian, and armor. 
Confirmation: That can be done with inheritance, the ships can be of two classes. To test, check if the civilian ships sink from first hit, no matter how long they are.


**I**ndependent: at this time this can be done without interfering with other user stories, since it re-structure the game.
**N**egotiable: it's negotiable because the user story still can be done another way.
**V**aluable: it's valuable becuase it makes dealing with different type of ships much better.
**E**stimable: Since we have a set of ships, we can estimate how much of the ships will have which type.
**S**mall: Adding two inherited classes is straightforward, especially that we already have an implemented base class.
**T**estable: We can test this user story by making sure that civilian ships sink from first hit, and military ships take few hits to be sinked. 