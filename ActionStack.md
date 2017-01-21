The ACTION STACK (part of every hero's implementation as variable named _actionStack_) is the brain behind what that bot is going to do. It is, as its name implies, a STACK in the Data Structure sense; meaning that it is LIFO (Last In, First Out). 

Every stack starts with the action ACTION_IDLE inserted as the bottom-most action. As actions are put on the stack (through the bot's "brain" (aka "_decision_tree.lua_"), they must be completed before they are removed off the stack. If an action on the stack is being executed and a higher-priority action is determined as needed it is put on top of the current function and the bot switches behaviors to respond to the new higher-priority need. Once that need is completed that action is popped from the top of the stack and the bot resumes the previous action it was doing. There is one exception, the ACTION_IDLE, which is never removed from the stack and represents the bottom of the stack.

Actions are put onto the stack by _Determine_XYZ_ functions if evaluated to "true". Currently the Determine Functions are (in order of priority from highest to lowest):  
+ **Determine_ShouldIRetreat** - checks if we need to retreat (for various reasons: creep dmg, tower dmg, enemy hero dmg, perceived enemy hero dmg against us based on stuns they have and how much dmg they could do during that period).  
+ **Determine_ShouldIFight()** - check if we have the upper hand at the current moment in our local environment (aka - could we kill an enemy near us in a short, 4 seconds, period of time if we use all our skills)  
+ **Determine_ShouldGetRune()** - check if we should pick up a rune. Currently only returns true if we see a rune within 1000 units of distance from us as being available for pickup; no pathing or logic currently exists to get within that distance at any specific time  
+ **Determine_DoAlliesNeedHelp()** -  
+ **Determine_ShouldTeamRoshan()** -  
+ **Determine_ShouldIPushLane()** -  
+ **Determine_ShouldIDefendLane()** -  
+ **Determine_ShouldRoam()** -  
+ **Determine_ShouldJungle()** -  
+ **Determine_ShouldWard()** -  
+ **Determine_ShouldLane()** -  
+ **Determine_WhereToMove()** -  

Actions are popped of the stack when completed by the _DoXYZ()_ function that corresponds to the appropriate _Determine_XYZ_ which was evaluated as "true"

TO BE COMPLETED