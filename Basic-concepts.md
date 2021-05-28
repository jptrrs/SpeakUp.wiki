**SpeakUp** is a _Social Interactions Framework_ (SIF) mod for **Rimworld**.  
It works by using XML and C# files. Specifically, while C# resources make up the framework itself, XML files are used to fill in the framework. So you are not required to have C# skills to manage SpeakUp dialogues, as XML is enough.  

**Patches.xml** (in the Patches folder) contains the opening sentences, while **Interactions.xml** (in the Defs folder) contains the reactions.  
Each line of dialogue happens between 2 pawns. The pawn speaking the line is called **INITIATOR**, while the one who is listening to the line is called **RECIPIENT**.  
The XML writing rules for **SpeakUp** are based on a mix of:  
- C# mechanisms already available in vanilla
- C# mechanisms coded by [JPT](https://github.com/jptrrs), either new or vanilla-based
