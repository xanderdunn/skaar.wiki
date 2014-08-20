##### Using a Story Manager Event Instead of Attaching a Script to an Object
It's good practice to activate scripts through the Story Manager rather than attaching scripts to existing items in the game.  This increases mod compatibility.  As an example, here we'll create a Story Manager event with a quest that activates a script whenever the player dies.

1. Object Window -> Character -> Quest.  Right click on any Quest -> New. 
  - Quest Data
    - Event -> Kill Actor Event
    - Set the ID to a name to be used in the Creation Kit, such as "SkaarPlayerDeathQuest"
  - Quest Stages
    - Right click on left-hand pane -> New.  Index -> 0.  
    - Select Start Up Stage.  This makes this stage the first stage that's activated for this quest.
    - Right click on the Log Entry area -> New.  This adds an EMPTY log entry.  Leave it this way.  This way, it won't show anything in the player's quest log.
    - In the Papyrus Fragment tab, add some code to it: `Debug.Notification("Player death quest fired")`
1. Object Window -> Character -> Sm Event Node -> Kill Actor Event
1. Right click on the very top node -> New Quest Node
1. Click on the newly created "Stacked Quest Node *"
1. Put a name for the node in the ID box, such as "SkaarKillPlayerQuestNode".  Select "Shares Event".  This makes sure the Story Manager doesn't stop on this event when it doesn't qualify for the given situation.
1. Right click on your Stacked Quest Node -> New Quest -> Select your quest.
1. Click on your Stacked Quest Node.  Right click in the Node Conditions area -> New.  
  - Condition Function: GetIsID
  - INVALID: Player
  - Comparison: ==
  - Value: 1.0000
  - Run on: Event Data -> Victim

Now, if you die in the game you'll see this notification at the top of the screen.