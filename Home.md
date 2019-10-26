# **UoM COMP90054 Contest Project**
- [1\. Home and Introduction](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/home)
- [2\. Design Choices (Offense/Defense)](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/2-Design-Choices)
   - [2\.1 Monte Carlo Tree Search](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/2.1-AI-method-1-%E2%80%93-Monte-Carlo-Tree-Search) 
   - [2\.2 Game Theoretic Methods: Minimax Game Tree](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/2.2-AI-method-2-%E2%80%93-Game-Theoretic-Methods:-Minimax-Game-Tree)
   - [2\.3 Reinforcement Learning: Approximate Q learning](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/2.3-AI-method-3-%E2%80%93-Reinforcement-Learning:-Approximate-Q-learning)
- [3\. Experiment of the Approach](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/3-Experiment-of-the-Approach)
- [4\. Conclusions](https://gitlab.eng.unimelb.edu.au/1003149/comp90054-pacman/wikis/4-Conclusions)

# **Youtube Presentation**
[Our presentation video](https://www.youtube.com/watch?v=4JJeblANa_Y&feature=youtu.be)  
Url: https://www.youtube.com/watch?v=4JJeblANa_Y&feature=youtu.be

# **Team Name**
PikachuGo

# **Team Members**
- Jiang Jun - junj2@student.unimelb.edu.au - 858878
- Zhang Hao - hao.zhang1@student.unimelb.edu.au - 984498
- Chen Chuqiao - chuqiao.chen@student.unimelb.edu.au - 1003149

# **Vulnerabilities in each version**
- Sep 30 version
   -  our defender fell into the loop with one of the potential invaders and ignored other invaders.  (e.g. map: RANDOM6519)
   -  our invader fell into the loop with the enemy's defender and could not find the other way back home.
   -  our invader cannot effectively recognize remaining entry to the enemy's area when its best entry was blocked.
   -  our invader would be blocked in the HuTong when the enemy's defender stop at the only entry of HuTong.
- Todo list
  -  Increase the priority of capsule for the invader
  -  implement mode switching of attack/defend
