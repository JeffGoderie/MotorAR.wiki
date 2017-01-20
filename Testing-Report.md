#Testing report

##Test design
The tests were performed with actual patients suffering from motor dysfunctions. Our commissioner managed to arrange three sessions with in total five patients. The main goal of the tests is to see how patients with impaired motor function perform in the game compared to a healthy person. During the development the game was tested by ourselves and other students all with fully functional limbs; having tests with actual patients provided the opportunity to see how robust the game mechanics and hardware are with unexpected arm movements. Another goal of the test is to verify whether elderly people have problems interacting with the Augmented Reality technology; we worked with the assumption that elderly people have no problems with the technology and the test was an opportunity to verify this assumption.
The test consisted of four parts; a therapist first conducted the motor function assessment in the traditional way, then the patient was briefed on how to play the game including a demonstration by one of the development team members, then the patient started playing the actual game and after the gameplay the player was asked to fill out a questionnaire.

###Testing the game functionality
Testing the functionality was done in three ways; by letting the patients play the game and see if they can smoothly run through it and complete the game, by letting the patients fill out a formal questionnaire with closed questions and finally by having an informal conversation with the patient.
After the therapist conducted the traditional assessment, the player was instructed on the game mechanics and how to play the game. In this instruction the player was briefed on all tasks in the game while the game was demonstrated. Once everything was clear the player played the game from beginning until the end. The gameplay, from beginning until the end, was repeated three to five times depending on the time and patient’s fatigue. 
After playing the game the patients were asked to fill out a questionnaire. This questionnaire was drafted by our commissioner because it had to be approved by the ethical commission of the LUMC hospital. The questions in the questionnaire are adapted standard questions which have been validated for previous research. We were able to review the questionnaire and drop some questions, we could not add questions because those questions were not reviewed by this ethical commission. The questionnaire consists of four parts, asking the players about the physical and mental strain of the game, about the experience of the movements of the virtual presence, about the game experience and about the system usability. The questionnaire is added in appendix A of this testing report, the questionnaire is in Dutch.
Finally, after completing the questionnaire the patient was asked in an informal way what they think about the game. Special attention will be given in this conversation to the features of the game; whether they function properly.

###Testing the player engagement
To test the engagement of the players, with the suggestion from our commissioner, Marina, the Game Experience Questionnaire (GEQ) is used, which is the third part in the whole questionnaire. There are seven dimensions of experience that are evaluated in the core module of GEQ, which are competence (CO), sensory and imaginative immersion (I), flow (F), challenge (CH), positive affect(PA), negative affect (NA), and tension and annoyance (TA). For the first five aspects, a high ranking is expected, while for the latter two a low ranking is expected. To minimize the stress for patients, 14 questions (out of 33) are selected from the core module of the GEQ (two questions for each dimension). 
A claim made by many authors of game literature is that a game engages players and makes them perform better than they would without playing the game. Comparing the pain scores for the traditional assessment conducted by the therapist with pain score for the game which both were asked in the questionnaire can verify this claim for the ChiroChroma game with the current test group.

###Testing the achievement of the game goals
Determining whether the goals in the game are achieved is straightforward; by letting the players play and finish the game. Determining whether the goals of the game are achieved is more complicated. The goal of the game is to objectively assess patients’ motor dysfunctions. To test if the game can deliver on this assessment, the data generated while playing the game is analysed and assessed. The game’s assessment can be compared with the therapist’s assessment to test whether the goal of the game is achieved.

##Description of the tests
###The test environment
To test the game our commissioner Marina managed to organise testing sessions with actual patients at LUMC. Marina works closely together in her research with the Technology in Motion lab of the Leiden University Medical Centre. The tests were conducted in the lab in Leiden; the lab is a large room in the hospital. For the tests we only needed a table to project the game onto and a chair for the player to sit on. 

###The test group
The test group consisted of five patients suffering from Parkinson’s Disease (PD) or stroke symptoms. The symptoms varied from limited control of arm or hand movements to heavy trembling throughout the entire body. The ages of the patients that tested the game ranged from 43 to 75 years old.

###Testing outcomes
Conducting these tests proved very insightful and many changes were made based on the testing outcomes. A description of all the tests can be found in Appendix B of this testing report. 

The general findings from the tests were:
* The initial size of the game interface objects were rather large. Some patients are not as tall and therefore their face is relatively close to the marker.
* The position of the colliders should not be in close proximity of each other. Players who have difficulties controlling their hand movements can accidentally move through colliders accidentally pressing buttons.
* Some players had issues selecting the colour they wanted because it was difficult for them to maintain the required hand gesture.
* Sometimes the game detected a pinch when the player was not pinching at all.

###Testing results
####Results with respect to the game’s functionality
All the players managed to complete the game; this indicates that the game is quite robust in handling a variety of motor dysfunctions.

Thanks to the useful feedback of our testers and observing the tests the following changes were made to improve the functionality:
* The virtual objects were made smaller to make sure everything fits in the field of view.
* The collider positions of the buttons were shifted and made smaller
* The colour selection bar is made invisible until interacted with; while it's invisible the position is indicated by a frame around the bar.
* The collider bar for the colour selection slider was made wider to make sure all colours can be selected regardless of where the player starts sliding.
* A custom pinch detection algorithm was written to replace Leap Motion’s standard pinch detection algorithm. The custom algorithm detects a pinch at the fingertips.
* The threshold for pinch-open and pinch-closed was made larger to avoid accidental pinch detection.

####Results with respect to the player’s engagement 
According to the results of GEQ, the results can be analyzed by aspects which are competence (CO), sensory and imaginative immersion (I), flow (F), challenge (CH), positive affect(PA), negative affect (NA), and tension and annoyance (TA). For the first five aspects, the score of five patients is 3.66 on average, while for NA and TA, the average score is 1.2 (the scale is from 1 to 5. Score 1 means strongly disagree, while score 5 means strongly agree). In the first five aspects, for CO, I, F, CH and PA, the average scores are 3.3, 3.6, 4.2, 3.8, and 3.4 separately. Therefore  the players felt quite competent, were involved in our game and enjoyed the game. Also they felt some challenge to complete this game. In addition, the amount of irritation the players felt during the game is quite low. 

Apart from the GEQ, we also asked the players the physical pain they felt before and after the game. Four out of five patient had the same pain score before and after the game. Only one patient felt more pain (from pain score 4 to 7 with the scale from 0 to 10). Thus most of the players were quite engaged in the game.

####Results with respect to the test load
From the questionnaire we can conclude that most players thought the game is difficult and they have to perform their best; two patients thought the game is physically demanding. However, most players could successfully perform all tasks with no stress, uncertainty, or annoyance in the proper pace. 

####Results with respect to the experience of moving in the virtual world
Players were aware of the events in the virtual environment but did not feel as a spectator. And they could see, judge, and interact naturally with the virtual objects. However, there was still some delay of some movements. Even though most players felt a little bit lost while playing the game, in the end most felt that they had mastered the game. The images, spectacles, device and technical paraphernalia did not bother the players during the game and there were no unfit visible objects or unrealistic images, therefore they could concentrate on the tasks. 

####Results with respect to the system usability scale
Most players thought that the game is easy to use, functions are well integrated and with most of players we observed a steep learning curve. At the same time, they felt familiar with the game and some players would like to play the game regularly. However, they felt like to have the support from a technical person and learn a lot before playing the game.  

####Results with respect to the achievement of the game’s goals
Referring to the results of experiments, all patients finished the game. To determine the achievement of the game goals, the figure of pinch distance changing with time is plot to see the functionality of the patient`s hand. Here the game data obtained from the patient experimented at 11:00 on 16th January.

It can be deducted from figure 1, below, that the pinch frequency is about
 
f=15(181.6-174.2)=2.02Hz

which can be regarded as a normal pinch frequency. Since there are five planes to colour in the game, there are five occurrences of pinching period in the test. For the sake of simplicity, only the first pinching period is shown in figure 1, the other recordings of pinching are similar to what is shown in figure 1. When the therapist checks the functionality of patient's hand, the interruptions, decreasing frequency and amplitude during pinching are considered as the benchmarks for motor dysfunction in the hand. During pinching, there was only one delay, no interruption, only one extremely large amplitude; the pinch distance changed regularly which suggests that the patient's hand works well. This conclusion matches the fact that this patient, suffering from stroke, performed quite well in the game. This conclusion is also in line with the fact that stroke patients typically are not less capable of pinching compared to non-affected persons; the pinching test is mainly for people suffering from Parkinson’s Disease.



Appendix A: Testing questionnaire
BELASTING EN ERVARINGEN T.A.V. AUGMENTED REALITY TECHNOLOGIE
 
Instructies: Hieronder staan een aantal uitspraken over het onderzoek met Augmented Reality (AR) dat u zojuist heeft uitgevoerd. De eerste uitspraken hebben betrekking op de belasting die u heeft ervaren tijdens onderzoek (deel A); de overige uitspraken hebben betrekking op de virtuele omgeving en uw bewegingen (deel B), uw spelbeleving (deel C) en  uw ervaringen met het gebruik van het systeem (deel D). Deze informatie helpt om een beeld te krijgen van de sterke punten en mogelijke verbeterpunten van dit deel van het onderzoek.
 
Geef bij elke vraag het antwoord dat het meest van toepassing is op uw situatie. Omcirkel a.u.b. één antwoord voor elke vraag. Als u twijfelt hoe u een vraag moet beantwoorden, kiest u dan voor de mogelijkheid die uw keuze het meest benadert.
 
 
Duur van het experiment
(in te vullen door de onderzoeker)
AR                    	…………………………….. min
Klinische tests   …………………………….. min
Totaal                 …………………………….. min
Rol binnen het experiment
n patiënt met AR bril op locatie
o arts met AR bril op locatie
o arts op afstand
 
 
 
A.      BELASTING
Sterk
mee oneens
Neutraal
Sterk
mee eens
1.   	Ik vond de taak mentaal uitdagend
1
2
3
4
5
6
7
2.   	Ik vond de taak lichamelijk zwaar
1
2
3
4
5
6
7
3.   	Ik kon de taak succesvol uitvoeren
1
2
3
4
5
6
7
4.   	Het tempo van de taak was te hoog
1
2
3
4
5
6
7
5.   	Ik was onzeker, ontmoedigd, geïrriteerd of gestrest
1
2
3
4
5
6
7
6.   	Ik heb mijn uiterste best moeten doen
1
2
3
4
5
6
7

 

B.      ERVARINGEN MET BEWEGEN IN DE VIRTUELE WERELD (PRESENCE)
Sterk
mee oneens
Neutraal
Sterk
mee eens
1.       Ik had het gevoel dat ik een toeschouwer was (ik had zelf weinig invloed op wat er gebeurde)
1
2
3
4
5
6
7
2.       De bewegingen die ik heb gemaakt, lijken op de bewegingen die ik in het dagelijks leven maak om echte voorwerpen te verplaatsen
1
2
3
4
5
6
7
3.       Ik was me erg bewust van gebeurtenissen in de virtuele omgeving
1
2
3
4
5
6
7
4.       Ik kon goed voorspellen wat er zou gebeuren  in reactie op mijn bewegingen
1
2
3
4
5
6
7
5.       Ik kon de omgeving, voorwerpen en gebeurtenissen goed zien
1
2
3
4
5
6
7
6.       Wanneer ik een echt voorwerp vastpakte of verplaatste, klopte dat wat ik voelde met hetgeen ik zag  (NB: alléén bij gebruik van echt voorwerp)
1
2
3
4
5
6
7
7.       Ik kon goed inschatten waar de virtuele voorwerpen precies stonden
1
2
3
4
5
6
7
8.       Ik kon de virtuele voorwerpen gemakkelijk vastpakken
 
 
 
 
 
 
 
9.       Ik kon de virtuele voorwerpen goed verplaatsen
1
2
3
4
5
6
7
10.   De bewegingen van het virtuele voorwerp klopten met de bewegingen van mijn hand 
1
2
3
4
5
6
7
11.   Er was veel vertraging tussen mijn eigen bewegingen en het verwachte resultaat 
1
2
3
4
5
6
7
12.   De bewegingen voelden natuurlijk aan
1
2
3
4
5
6
7
13.   Aan het einde van het onderzoek, had ik het gevoel dat ik de taak onder de knie had.
1
2
3
4
5
6
7
14.   Ik ging helemaal op in de taak
1
2
3
4
5
6
7

 

 
Sterk
mee oneens
Neutraal
Sterk
mee eens
15.   Bij het uitvoeren van de taak werd ik afgeleid of gehinderd door de kwaliteit van de beelden in de bril
1
2
3
4
5
6
7
16.   De apparaten en technische spullen hebben mij gehinderd bij het uitvoeren van de taak.
1
2
3
4
5
6
7
17.   Ik kon mij goed concentreren op het uitvoeren van de taak
1
2
3
4
5
6
7
18.   Wat ik zag, klopte met wat ik hoorde en voelde. 
1
2
3
4
5
6
7
19.   De geluiden klopten met wat ik zag en voelde.
1
2
3
4
5
6
7
20.   Er waren voorwerpen te zien die niet bij de taak pasten.
1
2
3
4
5
6
7
21.   Tijdens de oefening zijn afbeeldingen of geluiden  door de computer gemaakt, die niet realistisch waren.
1
2
3
4
5
6
7
 

 
C.      SPELBELEVING
(Game Experience Questionnaire)
Helemaal niet
Een klein beetje
Enigszins
Behoorlijk
Heel erg
1.       Ik was geboeid door het verhaal van het spel
1
2
3
4
5
2.       Ik voelde me succesvol
1
2
3
4
5
3.       Ik voelde me verveeld
1
2
3
4
5
4.       Ik vond het indrukwekkend
1
2
3
4
5
5.       Ik vergat alles om me heen
1
2
3
4
5
6.       Ik was gefrustreerd
1
2
3
4
5
7.       Ik vond het saai
1
2
3
4
5
8.       Ik was prikkelbaar
1
2
3
4
5
9.       Ik voelde me vaardig
1
2
3
4
5
10.   Ik was helemaal geabsorbeerd
1
2
3
4
5
11.   Ik voelde me tevreden
1
2
3
4
5
12.   Ik voelde me uitgedaagd
1
2
3
4
5
13.    Ik moest er veel moeite in steken
1
2
3
4
5
14.   Ik voelde me lekker
1
2
3
4
5

 
D.      BRUIKBAARHEID
(SYSTEM USABILITY SCALE)
Sterk
mee oneens
Neutraal
Sterk
mee eens
1.       Ik denk dat ik dit systeem graag regelmatig wil gebruiken
1
2
3
4
5
2.       Ik vond het systeem onnodig complex
1
2
3
4
5
3.       Ik vond het systeem makkelijk te gebruiken
1
2
3
4
5
4.       Ik denk dat ik ondersteuning nodig heb van een technisch persoon om dit systeem te kunnen gebruiken
1
2
3
4
5
5.       Ik vond dat de verschillende functies van het systeem erg goed geïntegreerd zijn.
1
2
3
4
5
6.       Ik vond dat er teveel tegenstrijdigheden in het systeem zaten
1
2
3
4
5
7.       Ik kan me voorstellen dat de meeste mensen zeer snel leren om dit systeem te gebruiken
1
2
3
4
5
8.       Ik vond het systeem erg omslachtig in gebruik
1
2
3
4
5
9.       Ik voelde me erg vertrouwd met het systeem
1
2
3
4
5
10.   Ik moest erg veel leren voordat ik aan de gang kon gaan met dit systeem
1
2
3
4
5
 
 
Opmerkingen:



Appendix B: Description of the tests
12/01/2018
10:00-11:30
The first test was with a patient suffering from PD. Linda, the LUMC therapist, told us after the test that this day the patient was having a relatively good day with mild symptoms of PD. 
 ·  The patient could not see all the objects of the game in her field of vision. This was because the patient was not that large and she was sitting quite close to the table. In response to this point we made the ball and buttons smaller. 
 ·  The patient seemed to have found the edge of the collider of the plane selection button. She slightly moved her hand in this area to go through the different planes instead of lifting her hand. 
 ·  A different colour appeared in the image than she selected. This was because while selecting her intended colour the software recognised a pinch movement and started to fill the plane already with the colour selected at that instant. 
 · While she was pinching to fill a plane she often changed the colour she selected. To avoid this we asked her to play the game in a different order; we let her first select a colour, then a plane and finally start pinching to fill the plane with colour.

13/01/2017
12:00-13:30
The second test was performed with a patient who also suffers from PD. The main findings with this patients where that the distinction between buttons was not always clear enough; the patients accidentally switched planes when trying to fill another plane with colour. Another point that came from this test is that some patients have difficulties making a full fist; it is required to only extend the index finger to select a colour.

16/01/2017
9:30-11:00
This patient is suffered from PD, and he is difficult to raise his hand to the top of the table or above the table. This results to difficulties in selecting a plane for colouring.  And he trembled a lot, so he had some problem in selecting colour with index finger. 
·     When the user pinches, a filled area may become blank again because a different colour was selected.
·   If the user shakes a lot, the target area can be changed even the user does not pat the arrow while his hand stays on the arrow.
·    Sometimes when the user taps with index finger (without the thumb), the selected area is coloured.



11:30-12:30
This patient is suffered from stroke, and she is easy to get tired. Also she has some problem in stretching her hands and controlling every finger. Thus it is a little difficult for her to pat with palm to change the blank and pinching, and she is slow when changing from stretching hand to only stretching index finger. 
 ·  When selecting the colour, the user may change the area for colouring since the colour bar and arrows are a bit close.
·     Pinching with thumb and middle finger or ring finger can be recognized as right pinching.

14:30-15:00
The last patient that tested the game suffers from stroke symptoms. Due to the difficulties with selecting colours, especially the fourth tester had a lot of issues with this, the game was slightly changed; the colour selection bar was hidden until the player was in the collider box. The feedback from this last patient was that it made it difficult to find the colour selection bar when it was hidden. Another point she brought up was that the AR headset was quite heavy which made it uncomfortable.
