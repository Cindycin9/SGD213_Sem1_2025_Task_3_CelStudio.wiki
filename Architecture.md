## Overview
This section of the wiki discusses the technical requirements for 2D Sidescroller Rhineheart, what architectural options we have considered to deliver the project, a specific architecture which we will implement, and the reasoning behind the choice. 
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
* Talk about the interface architecture. Research the pros and cons. How could it work/or not work, in our project? Justify this thinking. 
Interface-based architecture 
**Pros**
* Can group together multiple project disparate types and treat's them the same way.
* Enables the system and software's to work together seamlessly in the project without the use of tags or layers.
* Maintains a component-based programming that enables code to be more manageable.
* Implementing the interface will be guaranteed to contain the methods contained in the interface.


**Cons*
* Interfaces cannot be serialized, cluttering up the inspector.


## Inheritance
* Talk about the inheritance architecture. Research the pros and cons. How could it work/or not work, in our project? Justify this thinking. 
# Chosen Architecture 
* This is where the chosen architecture/s are outlined.
* Need UML images here. 
* Justify why the architecture option was chosen. 

For this project, a component-based architecture was selected as the primary structure due to the advantages it has with modular design. This design approach will make it easier for the client to use the project as they desire once we have delivered it. Furthermore, it is an architecture type that we as a team are more familiar with, which assists in streamlining and simplifying project development.  