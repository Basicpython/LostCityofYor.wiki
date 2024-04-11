	Spirit
		Movement
			This was the first thing I worked on to see if I could get the physical idea working. I 3 scripts to achieve movement. 
			1- LookAtPlayer.cs
				(Applied to spirit model and dialogue canvas)
				Gets the Vector3 direction from the spirit to the player (MainCamera)
				Calculate the difference in its current direction to the correct direction
				Rotate with lerp and a lag factor to make this process slower
			2- MoveToPlay.cs
				(Applied to spirit model and dialogue canvas)
				Get the Vector3 direction from the spirit to the player (MainCamera)
				Calculate the distance to the player minus some radius
				Close the distance with lerp and a lag factor to make this process slower
			3- Float.cs
				(Applied only to spirit model)
				Modify the spirit's vertical transform with a sinusoid 
				
		Dialogue
			From the very beginning I knew that I wanted make something with dialogue. I didn’t know exactly what yet. When we pulled Lost Civilization, I was a bit stumped but someone mentioned a spirit and knew that that was what I wanted to do.
			
			The dialogue is shown through a canvas that is attached to the parent spirit object that stays with the spirit. TextMeshPro is used to display the text.
			
			The DialogueManager.cs script is responsible for executing dialogue. The spirit uses two methods of talking.
				1- Say
					Used whenever the spirit has something important to say like when the player finishes a puzzle. Will cancel any queued chat but will wait until after an active chat to run.
				2- Chat
					Used whenever the player is solving a puzzle and the spirit is idle. Most of the lore is spoken in this method. Whenever called to chat, it is queued and waits 30-90 seconds before any dialogue is shown. If a Say is called before the Chat during the queue time (like when a player solves a puzzle), it will be canceled. It cannot be canceled once the dialogue has been shown.
			This behaviour is obtained through the use of pseudo semiphores, just a boolean variable isSpeaking that acts as a semiphore. isQueued is also used to keep track of queued chats. A system of corouotines manages all of this so that other actions and updates can take place.
			
		Text
			Text is stored in a Dialogue.json file in Resources. The file has sections for each state in the spirit's FSM. Each section contains a list of phrases and each phrase contains a list of lines. Each line contains important data such as the text itself, the time for the text to be displayed (0=forever for Say) which is useful for Chats that the player might not be too interested in and will continue without input, and tone which is responsible for the sound that plays whenever the line is called.
			
		Lore
			It took me a little bit to think of some lore for the spirit. I love literature and have endeavored to write a few personal stories. Initially, I wanted the spirit to be trapped for centuries and the player would have to help it escape. This changed over time until I liked the idea of having the spirit be unaware of the amount of time that has passed and still think their home exists. I favored this approach because it hits harder when the spirit realizes this fact. I then considered the rescuing aspect and decided that it didn't sit right. I instead opted to have the spirit be "unsummoned" to finalize its journey into the afterlife to join it's family and friends. I didn't get to this part of the dialogue however. Right now, the json file is 600 lines long. With the amount I wanted to write, I would estimate that it would be around 1500 lines. 
			If you're interested, shoot me a dm and I can explain why I stopped early. 
			
		Sounds
			I made a few mockup sounds for the spirit that included atonal/microtonal notes that would form phrases, indicating its emotions. I eventually landed on an expressive recorder vst that I have in FL Studio. I made 25 different phrases with varying tones and emotions. Only 23 are in the game and less are actually used.
			
	Ritual
		Construction
			When I wrote this, only God and I knew how it worked. Now only God knows. 
			I know how it works but I struggled with global and local position for a solid day until something magical happened and it mysteriously started working and I haven't touched it since.
			
			There is a parent gameObject called Orbitals that contains children. The number of children = Radial Degree that are equally spread around a radius = Radial Radius. Orbitals spin = Radial Speed that spin all of its children with it.
			
			Each child is structured similarly, but are called Peripheral instead of Radial.
			
			Each grandchild (children of the children) are instantiated prefabs called tracers that (you guessed it) trace the pattern of their path in space with a particle system. This pattern is what forms the ritual circle on the floor.
			
		Controls
			The inputs are deterministic but very unpredictable. Through my hours of experimenting, I've not managed to stumble upon the same pattern twice. Here are a few parameters that make some interesting patterns that I found.
			
				// rd   rr  rs  pd  pr  ps
				// 5,   1.5,12, 3,  0.5,20      star
				// 5, 0.5, 63, 1, 1, -105       actual star
				// 5,   1.5,16, 5,  0.5,20      rounder star
				// 5, 0.5, -18, 3, 1.5, 30      rounder *actual star
				// 5, 0.5, -16, 2, 1.5, 40      rounderer star
				// 5, 0.5, 84, 1, 1, -105       curly star
				// 7,   2,  12, 7,  2,  12/20   concentric flower
				// 7,   1.5,  5,  7,  1.5,  12      morphing flower    ****
				
				// 3, 0.5, -30, 4, 1.5, 45      six point star
				// 3, 0.5, -30, 6, 1.5, 45      nine point star
				// 3, 0.5, -30, 8, 1.5, 45      twelve point star
				// 4, 0.5, -18, 6, 1.6, 24      2x 4 point star
				
				// 5, 0.5, -15, 3, 1.5, 25      round five point star
				// 5, 0.5, -15, 6, 1.5, 25      round ten point star
				
				// 5, 1, -15, 3, 2, 25          five point star
				// 5, 1, -15, 6, 2, 25          ten point star
				
				// 5, 0.5, -21, 6, 1.5, 25      sun thing
				// 5, 0.5, -23, 6, 1.5, 25      sun thingv2
				// 12, 1.5, 15, 5, 2, -18       wound spring (lots)
				// 5, 0.5, -30, 6, 1.5, 25      wound spring 5
				// 5, 1, -24, 4, 1.5, 30        wound spring 5 (2?)
				// 5, 0.5, -45, 6, 1.5, 25      round concentric 10 point star
				// 5, 0.5, -60, 6, 1.5, 25      round concentric pentagon
				
				// 4, 2, -6, 3, 1, -20          4 leaf ringed clover
				// 4, 0.5, -30, 6, 1.5, 20      2x 2 leaf clover
				
				// 5, 0.5, -16, 6, 1.5, 40
				// 5, 0.5, -16, 4, 1.5, 40
				
				// 2, 1.5, -10, 4, 1.5, 40      system of planets
				
				// 5,   3,  12, 3,  1,  20 
			
			Morphing flower was my favorite at the time so that was the one I chose to unsummon the spirit. 
			
			"Temporarily", I had made a UI for myself to change the parameters of the ritual with the intention of getting a better method for controlling the parameters that utilized the advantages of vr, but this was never implemented. 
			
		Purpose
			Initially, the ritual was meant to summon an object to be used to open the final door, but it was eventually repurposed to unsummon the spirit. I planned to do much more with it like make the unsummoning an entire event with cool animations and heartfelt dialogue but stopped early. Again, I can explain through dm.	
		
	Early work / Planning
		
![image](https://github.com/Basicpython/LostCityofYor/assets/163921724/82a967ab-3958-4813-b4bf-db2ff06e4011)
![image](https://github.com/Basicpython/LostCityofYor/assets/163921724/e1a7b361-f8bb-4dfd-9b17-fef42d024991)
![image](https://github.com/Basicpython/LostCityofYor/assets/163921724/e3dba424-7d72-4dc6-ac62-c70346684775)
http://sndup.net/j82v
http://sndup.net/d3nk
			
	Other
Can't think of anything else at the moment… Prob missing something though