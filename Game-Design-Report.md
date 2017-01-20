#Augmented Reality for Motor Function Assessment
##Game Design Report

















###IN4302TU - Building Serious Games

###ChiroChroma
###Project Team
###Producer: Pieter Jockin (1399268)
###Lead Developer: Rustam Alashrafov (4626761)
###Lead Designer: Xin Liu (4623886)
###Lead Artist: Jeffrey Goderie (4006232)
###Communicator: Lu Liu (4621832)
###Interaction Designer: Rustam Alashrafov (4626761)
###Quality Assurance:Pieter Jockin (1399268)
###SFX: Lu Liu (4621832)



In the following document several entities will be mentioned. To avoid confusion they are explained shortly here.
Patient, someone who is assessed to determine to what extent they suffer from motor issues, generally an elderly person. Interchangeable with Player.
Player, interchangeable with Patient
Therapist, someone who is charge of assessing the Patient’s motor functions. Interchangeable with Assessor.
Assessor, interchangeable with Therapist
Assessment task or hand gesture, these two terms refer to the hand movements that patients perform to assess their hand motor function.

##Purpose and reality
###Problem introduction and definition
Patients with impaired motor functions are currently subjectively assessed by therapists to determine the severity of their impairment. A therapist gives tasks for the patient to perform and determines the motor function on a, usually four-point, scale. The clinical community is looking for a more objective way to assess a patient with restricted motor function.
A game could prove a useful alternative for the current tests for two reasons. First, current tests are repetitive and considered boring, a game which engages the player will address this issue. Second, while playing the game the patient performs the assessment tasks and the motion camera’s capture the patient’s movement. A computer can analyse the data from the motion camera’s in an objective way.

###Purpose - Goal of the game
The purpose of the game is to engage patients with potential motor limitations in moving their arms and hands so that an objective assessment of their motor functions can be made. Since there are many complex and isolated movements and functions to be assessed, the decision was made to focus on a subset of movements rather than attempting to cover the whole spectrum. For this prototype the main gesture that is assessed, is the pinching motion where the patient repeatedly touches the tip of the thumb with the tip of the index finger to make a pinch and extends both fingers again. Other hand motions that are incorporated in the game is fully extending all five fingers and only extending the index finger while keeping the rest of the hand closed.

###Strategy
The strategy is to provide the patient with a game that entices them to move their arms and hands to their full capability. In order to achieve this the game elements should reward a player for improving the player's performance on the assessments.
Since it is possible that not every patient has the same range of motion, the game should be adaptable accordingly, and the reward system should respond accordingly as well.

###Augmented Reality
The game will be played in augmented reality. The client has expressed that augmented reality can “...facilitate unobtrusive, cost-effective, adaptive and engaging methods for objective evaluation of upper extremity motor dysfunction”. 
Using virtual reality over a physical assessment has several advantages. Having virtual objects imposes no strength restrictions on the patient. Even if a patient cannot grasp the object, the game could adapt the dimensions or shape of the object to allow the patient to eventually succeed. Another advantage over a physical version of the game is that movements made by the player do not have to correspond with a physical action. For instance grabbing a pen can be accomplished with a simpler movement if the patient is unable to make this movement. In this way the game in virtual reality can adapt to the patient’s capabilities. Using virtual reality also has some drawbacks that have to be taken into account. Virtual reality required wearing a VR headset, some patients require correction glasses and this could create problems. However, in the experience of our commissioner most patient can wear the VR headset together with glasses. In the tests that were conducted with the prototype some patients wore corrective glasses; the only issue that was created by wearing these glasses was that the weight of the headset put pressure on the glasses which was uncomfortable for the player. Another drawback is that patients do not get physical feedback from touching objects. This can make the movements feel unnatural. Extra attention was given to the visual feedback when interacting with virtual objects. For instance the colour slider only shows when the player is interacting with it. A final drawback that is mentioned, is that because virtual objects pose no strength restrictions on the player a lack of strength cannot be assessed.
The game is set in augmented reality over virtual reality for two reasons. First, there will always be some lag of the visualisation; this can create nauseousness. Second, interacting in a virtual world can create issues with the patient’s orientation. Using augmented reality over virtual reality allows the patient to see the real world as well as the virtual objects helping them to keep their balance.
In addition to these points, using virtual objects rather than physical objects reduces the amount of paraphernalia required to make the assessment.


##Game Concept
###Two stages
The general game concept is divided in two stages; a colouring stage and the game stage. First, the player colours a template image. Once the player indicates that the drawing is finished, the image is used to play a game with. 
In the prototype the template image is a beach ball. It consists of five planes that can be coloured. Once the ball is coloured, it is turned into a 3D ball and can be slingshotted onto a target disc. The ball is a simple image and was therefore very suitable as a first prototype to prove the concept; to show that these tools are fit for the purpose. 

###Goal in the game
The goal in the game in the first stage is to make a drawing. The player will create a drawing based on a template provided by the game. The player will fill the different planes of the template with colour. This stage is not scored, the player is challenged to be creative and make a beautiful drawing. During the tests it was confirmed that scoring is not necessary in the drawing phase; players were engaged and wanted to make a nice drawing.
The second stage of the game is scored. The game that was developed for the second stage was to shoot the drawn ball onto a target disc. The player will get a limited amount of attempts and higher scores are granted for hits closer to the centre of the target.

###How to achieve the goal
To make the drawing, the player has colours available. The player can select colours to fill the surfaces of the 2D image. To access the colours the player has to extend only the index finger and move it along the colour selection slider. To fill the selected plane the player has to perform repeated pinching gestures. These hand gestures are the input for the motor function assessment. For instance the frequency that the player can produce in touching their thumb with their index finger has to stay constant. Decreasing the frequency or amplitude of the pinches indicates a lack of motor function, according to the current motor function assessment tests.
In the second stage the players have to shoot the ball als close to the centre of the target as possible. To do so, the player will shoot the ball as if it is shot with a slingshot. The player gives a velocity and direction by grasping the ball and dragging it back a certain distance at a certain ange before releasing the ball. The ball is also subject to gravity.

###Relation in-game goal to goal of the game
In order to complete the drawing the player has to access the tools and in order to access the tools the player has to perform the chosen hand gestures. These hand gestures are input for the objective motor function assessment. The game is not about checking whether or not a patient can complete an assessment task (hand gesture) but to what extent the patient can complete it; therefore the threshold settings of the performance on the hand gestures is set quite loosely. Players playing this game will have at least some impairment, getting stuck because a patient cannot complete some gesture will not serve the goal of the game. In this way, while the player is making a drawing the player is also providing several hand function assessments.
The second stage of the game currently has no assessment of motor function in it. However, it is fun. A secondary objective of the game was to make it fun in order to let the game be replayable.

###Target group
The game is designed to assess the motor function of elderly patients, around 65 years and older. The patients have limited motor functions due to for instance Parkinson’s disease or because they suffered a stroke.
In the experience of the commissioner, elderly patients have no problems using Augmented Reality. She did previous experiments with a similar setup and there were no major issues. Our own tests confirmed this; even though sometimes elderly people attribute feelings and intentions to computers (players saying the computer does not “want” to do it) they had no more troubles using the technology then we ourselves had. Patients could wear the AR headset on top of their corrective glasses; however this does create some discomfort with the AR headset weighing on the glasses. Some points to keep in mind are that virtual objects should not be too small, a rule of thumb is not smaller than 3 cm.

###Game mechanisms and rules
####Stage one
When the game is played, a player colours the template image with a selected colour. First, the player selects the plane that is to be filled with colour, then a colour can be selected and the player can fill the plane with colour. While playing, the player is seated at a table wearing the AR Headset. The template drawing and the user interface is projected on the table. The player selects a plane, a colour and performs the required hand gesture to fill the plane with colour.
The rules of stage one are quite simple; colour, or don’t colour, each plane with a colour of choice by using the prescribed hand gestures.
* Plane selection
In order to fill a plane with colour the plane needs to be selected by the player. 
The template drawing is a set of planes enclosed by lines. Every plane can be filled with a different colour, one plane at a time will be filled with colour. Therefore, the player can select a plane as the “active plane”. The player can cycle through the planes by either pressing the ‘right’ button or the ‘left’ button; switching the active plane to the left or right. The buttons are positioned to the left and right of the template image.
* Colour selection
Below the template image, the colour selection slider is positioned. The slider is hidden when the player is not interacting with it; only a frame around the slider is shown to indicate its position. Once the player interacts with the slider, it appears and by sliding left and right the player can select a colour. The selected colour is indicated in the colour indicator above the colour slider.
* Colour filling
The planes can be filled with colour by the player. After the player has selected an active plane and a colour, the player can start filling the plane with colour. The plane is gradually filled with colour by random pencil or brush strokes, these strokes are generated by the software as a function of the pinching gesture performance. The coverage of the strokes depends on progress the player has made in performing the hand gesture. 

####Stage two
After the player is satisfied with the colouring the player can advance to stage two of the game. In this stage the player will get three attempts to shoot the ball at a target disc and hit it as close to the centre as possible. The rules for stage two are simple, pull and release the ball to shoot it as close to the centre of the target disc while accounting for gravitational pull.
* Moving to stage two
To signal that that the player has completed drawing, the player is required to hold their hand in front of the Leap Motion camera with their palm facing it for three seconds
* Shooting the ball
The ball is suspended in the centre of the table; to shoot it the player has to grasp it, pull it back and release to shoot. The angle from the origin to where the ball is released determines the direction of the trajectory. The further the player pulls the ball before releasing the more powerful the shot is.

####Performance measures and player feedback
The two stages have different challenges in them. The first stage challenges the player to make a beautiful drawing; the second stage challenges them to score as many points as possible.
Note that the performance in the game is different from their performance on the motor function assessment. The first stage of the game does not provide the player with any feedback. As the tests confirmed the players themselves are motivated to create a nice drawing and they persevere in acquiring the colours they want. In the second stage of the game the score is shown while the game is being played. The scoring of the second stage is quite simple; the player has three attempts to score as many points as possible. The target disc has five area’s; hitting the centre is worth 10 points, the first ring is worth 5 points, the second ring is worth 4 points, the third ring is worth 2 points and the outer ring is worth 1 point.

####The patient’s motor performance
In order to make the motor function assessment, the data on the player’s hand is recorded throughout the game. The data that is collected and stored roughly every 10th of a second; the data that is collected is the position of every bone in the hand and some reliability statistics.
With the data on bone positions, a hand model is controlled to recreate the player’s movements. A therapist can review the hand model to detect abnormalities; in the case of pinching the therapist would look for interruptions or a decreasing frequency or amplitude.

###The therapist interface
The therapist interface consists of two parts, the settings panel and the assessment panel.
The settings panel allows the therapist to change the game’s threshold settings. An important requirement of the game is that every patient can complete the game. In order to complete the game all the gestures have to be completed. Even though it was not required in any of our tests with patients, it could occur that a patient is so heavily impaired that they cannot perform the tasks to complete the game. For these occurrences the therapist’s settings panel was created; in this interface the threshold settings can be altered in order to make the software more tolerant. For instance the distance threshold between the thumb and index fingertip can be lowered to detect a pinch.
The therapist’s assessment panel allows the therapist to visually inspect the motor performance of the player while playing the game. A hand model is created and moves according to the data that the Leap Motion collecte while the game was played. Judging the hand model rather than watching the patient ‘live’ allows for the therapist to slow down the speed, re-watch segments, increase the therapist’s time efficiency with the automated testing but also the therapist can rely on precise measurements from the Leap Motion rather than relying on their vision.

###Game requirements
####Hardware requirements
Augmented Reality Headset \br
Leap Motion - The choice for leap motion was not our own, it was supplied with the AR headset. Beside this fact, it is an excellent and affordable motion tracking camera and one of the best available for general purpose motion tracking.\
DirectX11 Compatible Graphics Card\
4GB RAM\
Dual-Core CPU\

####Game engine
The game runs on the Unity3D engine. Combining AR with Leap Motion restricted this project to one of three game engines, Unity, Unreal and CryEngine. The game design does not pose strict requirements on the game engine so either of the three would be fit for the purpose. Based on these points, for this project Unity was selected because our team has experience using this engine. The engine capabilities and the language is well known to the team giving a strong basis to build the game.

###Challenges and dilemmas for the player
The game does not contain any complex dilemmas; the main dilemma is which colour to apply in the planes.
The game does contain some challenges. These are the physical challenges. The target group has limited motor functions; as we observed in the tests with actual patients it demands a lot of effort for these people to make certain movements.
The ‘game’ type challenges are in the second stage of the game; as discussed the player is challenged to shoot the ball as accurately as possible.

###Extending the prototype to the final game
The prototype is meant as a proof of concept, to show the used hardware and software can make an assessment of motor function. A point that was simplified for the prototype is the hand gestures. The final game can include multiple hand gestures. Currently only the first phase consists hand gestures. Including such gestures in the second stage of the game could be a valuable extension. Putting the same assessment gesture in both phases could prove or disprove the hypothesis that scoring a game improves player performance. 
For the prototype we used a rather simple template drawing to prove the concept, a beach ball. Extending the game could involve using a more complex image. Another image was also developed but could not be implemented; a butterfly image. A flappy-bird type of game was imagined for this game where the player turns the stretched hand to flap the butterfly’s wings. However, for this project the choice was made to develop the one game as well as possible rather than creating two games with lower quality.
Incorporating more complex hand gestures should also be the focus of subsequent development. Currently the prototype was tested while holding the leap motion camera. The headset has the leap motion mounted which will make the leap motion work more smoothly. Another advantage of using the headset is that the drawing is projected onto the table rather than shown on a monitor. This way, the player has physical feedback when it touches the drawing. This stops the player from moving his hand through the template when selecting a plane giving a more natural feel to the game.

###Recommendations for future development
In developing the game some insights were gained that could not be worked into the current prototype. This section addresses six of these insights: more game should be added, the motor function assessment could be automated, the automated assessment does not need to be based on the current assessment methods, Leap Motion can only assess the motor function of the hand, in further development more coordination should take place between the developers and the therapists and finally the fun requirement could be re-evaluated.

####Add more games
Currently there is only one game associated to the ball image. For this project a second image was created with 2D to 3D mapping but it was not used; mainly because the focus was on making the one game function as well as possible. Extending the project with more games allows for more motor functions to be tested.

####Automate the motor function assessment
In the current prototype, the therapist has to find pinching motions in the data and judge the motor function by visually inspecting the hand model. Moving to a fully automated and objective assessment method requires an algorithm that detects the pinching and reports the patterns; like the  decreasing of the amplitude, decreasing of the frequency or any interruptions. For this prototype, pinching was chosen as the assessment gesture; however the standard Leap Motion pinch recognition algorithm proved not very reliable. This made it difficult to filter the pinch data from all the data that was collected during the tests and therefore impossible to automatically present the pinches that were performed during gameplay.

####Fully move away from current assessment methods
In the current prototype the assessment is still based on current tests like the Unified Parkinson’s Disease Rating Scale. In assessing the pinch motion, the therapist is looking for a decreasing frequency or amplitude over time or any interruptions and bases the assessment on this. Having a motion camera allows the collection of large amounts of data. A way to move away from the current assessment methods could be to have a large number of people play the game that have full motor functionality. With this data, the way ‘healthy’ people move their arms while performing certain tasks can be recorded. With a large enough data set, pattern recognition algorithms could help in finding the way in which a hand is supposed to move while performing certain tasks and what the Leap Motion data should look like. Subsequently people who suffered a stroke or people who are affected by Parkinson’s Disease can play the game. The data generated by the patients can be analysed based on how their movement patterns deviate from the ‘healthy’ people’s  movement patterns.

####Integrate Kinect to test more body functions
Leap Motion only records the position of the arm from the wrist until the tips of the finger. For a full motor function assessment more data is required. Integrating a Kinect or another type of motion camera that records the entire body can help with this. An important function that can be tested is the reach of the arm; current assessment methods test for instance the patient's ability to repeatedly stretch their arm and touch their nose. Leap Motion can not provide data on this while a Kinect could.

####More coordination with therapists
In the development of our prototype it was not possible to coordinate the development with the therapists. This forced us to make assumptions about what was important to the therapists. This led us to focus on the pinching as the main assessment gesture. Later we learned that this assessment is mainly relevant for patients afflicted by Parkinson’s Diseases and less relevant for patient afflicted by a stroke. Another point that would have benefitted from more coordination with the therapists was the therapist’s interface; the design choices for the assessment panel were based on our own judgements.

####Re-evaluate the ‘fun’ requirement
One of the requirements, as described in this report, is for the assessment game to be fun. However, loosening this requirement would greatly simplify the development process. A fun game increases the replayability and possibly the engagement and performance of the players; further research could go into confirming whether the engagement positively correlates with the player’s performance on the assessment gestures. Replayability is a nice side-effect of making the game fun, but whether replayability is a requirement could be debated. Does a patient really needs to be assessed so often that the repetitiveness becomes an issue?