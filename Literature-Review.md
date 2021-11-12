COMPUTER SCIENCE LITERATURE REVIEW REPORT

# **Özet**

Oyun geliştirme alanı büyüdükçe oyun severlerin de beklentileri arttı. Bu beklentiler sonucunda oyun geliştirenler kullanıcıların beklentilerini karşılamak için oyunlarda değişik teknikler kullanmaya başladılar. Tek oyunculu oyunlarda kullanıcıların oyundan aldıkları keyfin artması için oyun içinde bulunan rakiplerinin güçlendirilmesi yoluna başvurdular. Bu onlara, oynadıkları oyunu yapay zekaya karşı değil de gerçek bir oyuncuya karşı oynuyormuş gibi hissetmelerini sağladı. Oyun geliştiriciler oyunlarını hazırlarken yapay zekayı etkili bir biçimde kullanmaya başladılar. Bu yazıda, yapay zekanın bir araba yarışı oyununda nasıl çalıştığını değerlendirmek için geniş bilgisayar bilimi literatürünü araştırıyoruz. Bu konuyla alakalı makalelerden alıntılar yaparak konuyu detaylı bir şekilde inceleyeceğiz. 


# **Abstract**

As the game development field has grown, the expectations of gamers have also increased. As a result of these expectations, game developers started to use different techniques in games to meet the expectations of the users. In single-player games, in order to increase the enjoyment of the users from the game, they resorted to strengthening the opponents in the game. This made them feel like they were playing the game against a real player, not an artificial intelligence. Game developers have started to use artificial intelligence effectively while preparing their games. In this article, we search the vast computer science literature to evaluate how artificial intelligence works in a car racing game. We will examine the subject in detail by quoting from articles related to this subject.

# **1- Introduction**

	The love of playing games, which started from childhood, has become an addiction of young people, adults and even the elderly. Nowadays a simple game usually presents a situation where “players engage in an artificial conflict, defined by rules and results in a quantifiable outcome” [1]. Artificial conflicts used within games often require players to achieve certain achievements to earn points. For example collecting something, overcoming an obstacle, passing a vehicle etc...  By playing such games, the younger generation has gained competencies such as easily obtaining information at a younger age and using this information effectively. Thanks to these skills, they tend to easily solve the problems they encounter in daily life.
 	The artificial intelligence (AI) community has witnessed a similar transition from the “classical AI games” such as Samuel’s Checker Player and Waterman’s Poker Player to the contemporary AI techniques adopted in electronic games [2]. As a result, the game developers improved the games and elaborated the point collection a little more. Different features have been added to the games, the environments have changed and a fluent progression method has been applied to the games. As the game progressed, dynamic developments began to be presented to the players. The developers have made these changes to increase the pleasure of the players they take from the game, and these changes has offered different experiences to the players.
	The game WASD  is an up-to-date car racing game where you compete against artificial intelligence on different maps offered to you, with moderate difficulty, giving you fun moments. The main goal of the player is to reach the finish before his opponents(AI). While striving for this purpose, different models on the map will meet him/her. 


# **2- Literature Review**

	Research has been done to bring the performance of artificial intelligence to the level that it behaves like a human. Artificial intelligence in games is often called bots. Developing bots, that is, increasing the performance of artificial intelligence, causes a user to feel more happy while playing games and to think of himself as playing against a real user in the face of the power of artificial intelligence. In fact, users who play against powered artificial intelligence constantly express how hard it is to beat the bot against them. This powered bot usually represents artificial intelligence used at the end of games or episodes. To give an example of a game with strong artificial intelligence, it is FIFA [3], one of the most popular sports games where the objective is to score goals by passing all the players in the opposing team. To give an example of a simpler bot system, PacMan's artificial intelligence controlled ghost enemies can be given as an example. Ghost enemies can come towards the user because improved artificial intelligence algorithms are used.
	 There are various artificial intelligence algorithms used in games. These are decision trees, finite state machine, and fuzzy state machines. To give an example of games that use the finite state machine algorithm, the ghosts in PacMan can be an example of this algorithm. A  finite-state machine is a model used to represent and control execution flow [5]. It is perfect for implementing AI in games, producing great results without a complex code [5]. This tutorial describes the theory, implementation and use of simple and stack-based finite-state machines [5]. 
	To give different examples, in car racing games, users constantly make different maneuvers while driving to get their car to the finish line in minimum time. That is why, bots need to do more than just go straight and turn left and right to look like a real user. For this reason, artificial intelligence needs to make constant and minimal maneuvers in order to be good in the race.


# **3- Game System Design**

	The Waypoint System with Vector Calculations, which is used to move the artificial intelligence forward, is a coordinate consisting of points on the race track that are invisible to the user and determine the position of the artificial intelligence. 
	Another method used by artificial intelligence is trigger detection and artificial environment perception. Trigger detection, which is popular today, is one of the different mechanisms used in many games. It allows the objects in the game to perceive each other. Thanks to this mechanism, the vehicles in the game determine what they will do when they encounter an obstacle.

# **4-Implementation of Game System**

	Unity is a cross-platform game engine developed by Unity Technologies, first announced and released in June 2005 at Apple Inc.'s Worldwide Developers Conference as a Mac OS X-exclusive game engine[6]. The engine has since been gradually extended to support a variety of desktop, mobile, console and virtual reality platforms [6].
	MonoDevelop (also known as Xamarin Studio) is an open-source integrated development environment for Linux, macOS and Windows [7]. Its primary focus is development of projects that use Mono and .NET Framework [7].

# **5-Conclusion**

	Artificial intelligence used in game development has become an indispensable subject of this market today. This system, which is used in almost all games, is very important for users not to feel alone while playing single-player games and to think of their opponents as a real player. In addition, in multiplayer games using artificial intelligence, users can be more successful in multiplayer platforms by training themselves in artificial intelligence mode to improve themselves. In our article, we discussed the subject of game development with artificial intelligence and made a detailed literature search on this subject.


# **6- References**

[1] K. Salen and E. Zimmerman, Rules of Play: Game Design Fundamentals, vol. 1, MIT Press, 2004.
[2] Marvin T. Chan, Christine W. Chan, and Craig Gelowitz, Development of a Car Racing Simulator Game Using Artificial Intelligence Techniques , Received 29 June 2015; Revised 30 September 2015; Accepted 8 October 2015.
[3] FIFA 22:  https://www.ea.com/games/fifa/fifa-22.
[4] J. DeNero and D. Klein, “Teaching Introductory Artificial Intelligence with Pac-Man,” http://www.aaai.org/ocs/index.php/EAAI/EAAI10/paper/viewFile/1954/2331.
[5] Finite-State Machines: Theory and Implementation: https://gamedevelopment.tutsplus.com/tutorials/finite-state-machines-theory-and-implementation--gamedev-11867.
[6] Unity Game Engine: https://en.wikipedia.org/wiki/Unity_(game_engine)
[7] MonoDevelop: https://en.wikipedia.org/wiki/MonoDevelop











