## Overview
This section of the wiki discusses the technical requirements for 2D Sidescroller Rhineheart, what architectural options we have considered to deliver the project, a specific architecture which we will implement and the reasoning behind the choice. 
# Architectural Options
## Component
Component-based coding is an approach that uses modular parts, referred to as components. In the context of Unity, it means that every game object comprises individual components, which are each responsible for a specific behaviour or ability. For example, one could control moving, whilst another is responsible for detecting collisions. As a result, the component-based architecture approach removes the need to create long scripts and instead breaks everything down into specific components. Component-based coding promotes reusability, modularity, and reliability. 

**Pros**
* Highly modular, making behaviours and mechanics easy to swap, add, or remove without directly altering code.
* Easy to maintain a project. Bugs can be easily isolated to specific scripts, making it easier to identify fixes and issues. Overall, component-based coding reduces the risk of bugs, especially ones that cause system-wide errors.  
* Allows for a workflow that is designer-friendly, making the project accessible for people who fulfil other roles. 

**Cons**
* Can lead to a large number of scripts. If not organised well, this can be overwhelming. 

Component-based architecture could work very well for this project, as it allows for flexibility. This architecture allows game objects to be composed of reusable components, such as movement, health, and collision detection. It provides flexibility when implementing separate behaviours for different characters or objects. It works well for a 2D side-scroller where many game objects share common functionality or traits, as it promotes code reuse. While it could lead to a large number of scripts, with the proper organisation and naming conventions, this potential complexity can be mitigated. Overall, component-based architecture is highly compatible with Unity and suits the needs of this 2D platformer project.    
## Interface 
Interface-base architecture utilizes a collection of method signatures and properties that are synced with similar behaviors. The abstract design creates a contrast of classes, once implemented as an interface, the class instance is used as an instance of that interface. This simple function enables a clear association between each system that guarantees the consistency of key gameplay features.

**Pros**
* Can group together multiple project disparate types and treat's them the same way.
* Enables the system and software's to work together seamlessly in the project without the use of tags or layers.
* Implementing the interface will be guaranteed to contain the methods contained in the interface.
* Manageable interfaces to call actions like IDamagable, PlayerHealth.


**Cons**
* Interfaces cannot be serialized, cluttering up the inspector.
* Creates redundant code in classes that implement multiple interfaces since there is no implementation code.

Interface-based architecture is a useful tool for managing a collection of method signatures and properties for this project, since it's easy to maintain. The Interface architecture allows a class or struct to implement an interface by using methods and properties which match the signatures declared by the interface. For example, you can Pickup Items and Open loot with a single check, or declare an interface like IDamageable, or PlayerHealh. This method works wonders for a 2D side-scroller as it provides a wide distribution of implementations that express the same interface. However, interface could lead to redundant code in classes that implement multiple interfaces since it has no implementation code. This can be easily avoided by using single purpose micro scripts. Therefore, the use of a Unity's interface-based architecture will most likely be used for this 2D platformer project.
## Inheritance
Inheritance architecture, in the context of game design, is a coding structure where objects like characters and enemies share common features through a parent-child class system. This allows game developers to reuse code and new features more easily and organise game elements more effectively, making development faster and more manageable.
For example, you might have a basic Enemy class with shared stuff like how fast they move or how much health they have. Then you can create other classes like Goblin or Dragon that automatically get those things but also have their unique attacks or powers.

**Pros of Inheritance:**
*	Less repetition – you don’t have to write the same code over and over.
*	Cleaner code – everything’s organised nicely and easier to understand.
*	Quick updates – changing one thing in the parent class updates it for all the others.
*	Works well with shared logic – you can treat different enemies the same way in parts of the code.


**Cons of Inheritance:**
*	Too dependent – changing the parent can accidentally mess up the children.
*	Not super flexible – doesn’t work great when characters need a random mix of abilities.
*	Can get messy – big inheritance trees are hard to manage.
*	Hard to mix behaviours – like flying + invisibility + swimming all in one character.



**How This Fits Our Game**
If our game has clear character types, like different enemy classes or roles, inheritance makes things way easier. But if we want to mix and match powers or behaviours, it might not be the best option. In that case, we could use a component-based system instead, where characters are built from smaller, reusable parts.

**Conclusion**
Inheritance is a solid way to keep game code neat and simple—if we don’t need too much variety. If our game has lots of ability combinations, we might need something more flexible.

<kbd> <img src="https://cdn.discordapp.com/attachments/1354346354691936269/1368262283750408368/image.png?ex=6817950d&is=6816438d&hm=8fa3adb88ade0c737a2dada7b85739fded9519ca13f0878838c651b40c3e1a0c&" /> </kbd>

For this project, a component-based architecture was selected as the primary structure due to the advantages it has with modular design. This design approach will make it easier for the client to use the project as they desire once we have delivered it. Furthermore, it is an architecture type that we as a team are more familiar with, which assists in streamlining and simplifying project development. 
As well as component-based architecture, the interface-based design will be employed where appropriate, particularly for defining common behaviours across different systems. This approach supports cleaner communication between systems and ensures consistent implementation of key gameplay features.