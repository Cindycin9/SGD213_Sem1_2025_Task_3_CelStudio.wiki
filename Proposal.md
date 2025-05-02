# Project Overview 
This section summarises the project's purpose, scope, and overall goals. It outlines all relevant information regarding the project, from general information to key design decisions and intended outcomes that satisfy the requests of the client. 
## Design 
### Project Name 
2D Sidescroller Rhineheart
### Description
This project seeks to fulfil our clients' job request:
> I'm looking for a simple 2D/3D sidescroller platformer game (2D sprites or 3D models - Must be sidescrolling). I want to focus on the art and I'm not so good with programming. I would need the game to be laid out in a way I could make levels, and enemies, control a player, and create pickups. I would like the player to be able to walk, run, jump, and be damaged. This would be very similar to the old-school Mario games! However, I want to put my art spin on it. 

Ultimately, this project will be a 2D sidescroller, rather than 3D, as it better suits the team's strengths and time constraints. Functionality and the overall game feel will be similar to classic Mario, with variations in functionality added at the client's request. The client possesses minimal programming knowledge but desires to implement their custom art assets. To accommodate this, we as a team are responsible for all programming and technical implementation, ensuring that the project is as accessible and user-friendly from an asset integration and level design standpoint. We plan to design the project using tile sheets and clearly defined placeholder assets with dimensions marked on them. This allows the client to easily create their own assets according to scale and implement them without needing to modify any code. The project is being developed with flexibility in mind, enabling the client to design and build their own levels with minimal technical barriers. 

Overall, our goal is to deliver a functional, customisable framework that meets all the clients' needs, allowing them to achieve their creative vision without needing to interact with any code.  
### Begin Date
7th of April 2025 
### End Date 
1st of June 2025 
# Justification
## Overview 
### Brief
The client is seeking a 2D or 3D sidescroller that is similar to the classic Mario games. They require technical assistance with this project, as they wish to focus on the art and are not confident in programming. Furthermore, our client wishes for basic movement functionality to be included, which consists of walking, running, and jumping. They also desire the implementation of player damage, enemies, and pickups. This project will be created with accessibility in mind as the client wishes to be able to create their levels with ease and implement their art assets without the need to access code directly.

**Systems to be implemented based on the job request:** 
* Player movement - Walking, Running, Jumping. 
* Player can be damaged - A player health system. 
* Enemies
* Pickups 

In order to make the project more accessible for the client, we will be using tile sheets to build the levels, as this coincides with their desire to make the levels and gives them the freedom to include their own assets. Furthermore, to make overall asset inclusion easier, we will implement placeholder sprites/assets with dimensions marked on them for easier implementation on the client's end. 
### Communication
Would you like the retro style side scroller like Super Mario Bros where the player movement is restricted and basic. Or would you like the modern side scroller where the player has more freedom with their movements, like Hollow knight?
> I would say for this project I'm only really looking for basic movement like in the old-school Mario games. I'm not too sure what Hollow Knight is.

Would you like us to implement a main menu, death screen and/or victory screen?
> A simple start-screen that plays the level on any input will suffice. This would be similar to the death and victory. A simple text displaying "Game Over" and "You Win" with any input bringing the game back to the start-screen. Although, the player should be able to die 3 times before a total game over. 

Do you want a general UI overlay that displays player health and other relevant information?
> If there's extra time I'd love to see UI displaying health and coin collection! 

Would you be interested in including power-ups as part of the collectable system? For example, features like super speed, double jump, or other power-ups, similar to those in Mario.
>I'd be interested in having a system in-place for powerups.. Similar to the coin except it adjusts some values of the main character. 

Would you want the player to die instantly upon taking damage or have 5 lives which can be represented as hearts though the UI? 
> Dying instantly and respawning would work fine here! Although, any extra work to add a health system will be appreciated. A second of invulnerability and a slight push back when damaged would work if you did go down this route. Although, I would scope for instant death depending on how much time you have. 

Would you like environmental enemies that are stationary and/or physical enemies that have movement?
> Both would be great. At least one patrolling enemy is what I'm envisioning. 

Would you like the player to defeat enemies by attacking them with pickups? Or would you rather the player avoid enemies by manoeuvring the environment?
> Similar to the retro Mario games, I'd like the player to be able to jump on some enemies to kill them. Although, jumping on hazards will kill the player instantly. 

If you want a health system. Would you want the player to pickup hearts to restore their health?
> Instant death works well here. Although, if you do add a health system with a heal pick-up that would be amazing to see. 

If the player falls off the edge of a platform into the void, it results in instant death?
> Yes, that would be the idea. Respawning at the start when the player dies would be good. 

If the player dies, will the player respawn at the start of the level, or are there checkpoints throughout?
> Maybe one checkpoint in the middle to test?

If the player falls off a platform, do they respawn at the beginning or at the last platform they fell from?
> At the start or at a checkpoint, if you have time to implement it. 
## Justification 
Based on the communication with the client, there are additional systems and mechanics that we will plan to include in the project scope. These consist of: 

* **UI** - Include a simple start menu, game over, and victory screen. Any input should bring the player back to the start screen. _If time allows: Implement peripheral UI for a player health bar and pickup counter._ 

* **Powerup Collectables** - Implement a powerup pickup that alters (or adds) a particular attribute of the player. This pickup does not interact with other game objects. 

* **Player Health System** - As a baseline, the player will have three lives, dying instantly upon taking damage. The game will end when all lives are exhausted. _If time allows: Implement a health system, whereby the player takes damage instead of being destroyed instantly. The player will gain a second of invulnerability as well as being pushed back slightly. In this system, the player will possess five lives, as this better balances the game. Having five lives will result in a better player experience in the event that the client creates complex levels._

* **Enemy Types** - The project should include both environmental hazards and traditional enemies. We will implement a environment hazard such as spikes and one patrolling enemy. All attributes of these enemies will be available to change in the engine editor, so if the client desires more enemy diversity, they will be easy to duplicate and have their sprites and stats changed.

* **Dealing Damage** - The player will deal damage by jumping on the enemy's head. However, no damage can be dealt to environmental hazards by the player. No power-ups will be included that can directly damage the enemy. 

* **Checkpoints** - A checkpoint system will be included if time allows. Only one checkpoint per level, positioned about halfway through. 

* **Respawn** - The player will either respawn at the start of the level or a checkpoint. In the event that the player falls off the map, the respawn mechanic will operate the same as taking damage. _If time allows: When the player falls off the map, they will respawn at their last location from which they fell. For example, if they fall off a platform, they will respawn on that platform._

* **Health Pickup** - Provided that the Player Health System is implemented and time allows, the project will include health pickups. These will restore one instance of health to the player. There will be no overhealing. 
# Statement of Works 
### Requirements 
* Implement player movement - sprint, walk, jump.
* Implement player take damage. 
* Implement pickups and powerups.
* From the submission of this technical specification, the product needs to be produced in 4 weeks. 
* The project should be similar to classic Mario games. 
### Expectations
* Project delivered on time. 
* Update client on progress. 
* Communicate with the client when difficulties are encountered. 
* The project caters for the inclusion of art assets. 
* Level creation is intuitive and straightforward. 
### Assumptions
* The pickups only affect the player character and do not influence the game environment or enemies. 
* All relevant components and variables should be accessible in the editor. The client should have no need to access the code. 
* Included temporary assets will have their dimensions displayed for easier art creation and integration. 
* Does not require UI and assets to be of high quality visually. 
# Milestones
The table below breaks down the production pipeline to deliver this project to deliver this project by the deadline. 

| Phase             | Completion Date |
|-----------        |:---------------:|
| Sprint 1          | Week 10         |
| Sprint 2          | Week 11         |
| Sprint 3          | Week 12         |
| Quality Assurance | Week 12         |
| Final Adjustments | Week 13         |
| Ship Product      | Week 13         |

To meet the client's expectations, each sprint will occur over one week for three weeks, with the fourth week being used to finalise and ship the product. Below is a more detailed overview of what each sprint will consist of. 
* **Sprint 1** - The basic requirements of the project will be completed. These are the originally outlined requirements described in the job description. 
* **Sprint 2** - Implement the additional agreed-upon mechanics and systems. With a focus on UI, Player Health, and Power-ups. 
* **Sprint 3** - Implement all remaining additional mechanics and systems. Begin quality assurance, which involves playtesting and noting any changes that need to be made. 
# Agreement
Work will be completed to fit the provided Statement of Works.
## Signatures 
| Client Name | Date | Signature |
|-------------|------|-----------|
|             |      |           |

| Team Rep | Date | Signature |
|----------|------|-----------|
|          |      |           |
* Idk if this is necessary but it is on the example with a note that says _"If dealing in person, agreements should be signed so that additional work can be billed"_.
