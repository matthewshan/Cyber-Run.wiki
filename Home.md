# Making an Android Game in Unity: Cyber;Run
## Overview
For this Android programming tutorial, we will be learning how to create a game for an Android device using Unity and importing it into Android Studio. We will first create the game in Unity, then import the finished product into Android Studio for deployment. The steps in this tutorial can apply to any game you may choose to make in Unity, but for our purposes, we will be creating a variation of Flappy Bird we will call Cyber;Run. 

Our Cyber Run game will differ from Flappy Bird in two main ways. First, we will have a lives system. Any time the player bumps into an obstacle, they will lose 1 life, but be able to continue playing so long as they have at least 1 life left. After passing through 10 obstacle sets safely, the player will regain 1 life, up to the starting life count of 3. Each time they gain health this way, the number of obstacle sets the player needs to pass through safely in order to regain health will increase by 5. This change will make it easier to get a high score, while rewarding consistent, skilled play by allowing the player to continue longer. It also allows the player to make some mistakes without instantly losing all their points. Second, unlike the original Flappy Bird, we will implement our game in a landscape format. This makes it easier to see obstacles coming and navigate a path, making the game easier overall.


## Getting Started
Throughout this tutorial, we will use Unity and Android in the development of our app. Any version of Unity that supports Android development will work, but we have chosen to use Unity Version 2019.4.16f1, a version that released recently and will be receiving long-term support.

To install this version of Unity, first install Unity Hub from [this website](https://unity3d.com/get-unity/download). After Unity Hub installs, open it, then select the Installs tab on the list on the left side of the window. Click the Add button, select version 2019.4.16f1, and click Next. On the following window, **make sure you click the Android Build Support module and the two development kits that appear when you click to expand the module. If you do not use this module, you will not be able to build the project for an Android app.** After you have selected the Android Build Support module, go ahead and click Done, and the new version of Unity will appear below the Add button and start to download. This will probably take around 15-20 minutes to download and install, so be patient with it. You will know the download is finished when the blue bar at the top of its icon goes away.

As for Android Studio, we don’t need any fancy add-ons, so simply install it as normal. To do so, go to [this website](https://developer.android.com/studio/?gclid=Cj0KCQiA2af-BRDzARIsAIVQUOckFjjvFLGrXBXVEiHRCxrROJ9SJPY-gg5n9gC4X_53eK0l_E3auIMaAlYEEALw_wcB&gclsrc=aw.ds) and either download the default version if it is right for your computer, or select the appropriate version from the Download Options page. Once the download is finished, go ahead and launch it to make sure it opens correctly. If you don’t own an Android phone or mobile device, you will want to configure an emulator for an Android phone that works on your computer to let you test the app. To do so, make a new Android Studio project (the details of it don’t matter), then click Tools → AVD Manager. Create a new virtual device, choose whatever type of phone you want to use to test, and click next. Select a system image to use. We suggest any system image that is compatible with your computer and has API Level 19, as this API level is widely supported, but you can choose any version you like.

Lastly, if you’re following along with us to make our Cyber Run game, you can download the assets we used from our Github repository’s Assets folder. We have assets for the buildings the player must dodge between, a background screen, and multiple sprites for a ship for the player to control so we can have some animation on it, all created by us in a retro synth-wave style. Go ahead and download any or all of these assets to use for this tutorial, or you can create your own assets. If you choose to create your own assets, you’ll want to make sure you have a tall, thin sprite for a pipe-style obstacle, some sort of background image to make the game look nicer, and a small sprite for the player character. 

Once you have Unity Version 2019.4.16f1, its accompanying Android Build Support module, Android Studio, and your chosen assets for the game, you’re ready to begin making your game!


## Step-By-Step Instructions
### Creating the Project
1) Select New project

2) Selected 2D. Then give your project the desired name and saved location. *Do not include a semicolon in the project name! This will cause problems when we try to build it later on.*

3) You will now see a blank screen. First, let’s change the project type to Android. Go to File→ Build Settings. Click on the Android symbol under the Platforms window, then click the Switch Platform button. A loading bar will appear as the project switches over. Wait for it to finish. This may take around 5 minutes.

4) Let’s add some assets. First click on the Project Tab. Then right click on the assets and create a new folder called images. If you are following our tutorial exactly, drag all the images we provide (found [here](https://drive.google.com/drive/folders/18XYonYPLZ31FxQgWJrP2OntQJVdxiyQn?usp=sharing)) into this folder. 
    * Alternatively, if you are using your own assets, drag the images you have chosen into the images folder. You will need images for the player, the obstacle, and the enemy. Our provided images of these types are the ship and its variants for the player, the buildings for the obstacle, and the mine and its variants for the enemy. *This tutorial assumes that you are using our provided assets, so we will refer to the images for each component in terms of the ones we have provided. If you are not using our assets, be sure to select the appropriate asset for each step.*

### Building the Scene
Now that we've got the project set up, let's add our background and move our camera.

5) Lets first add our background. Grab the new Background1 asset and move it to the scene editor. (See image below)
![Step 5 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/scene-area.png)

    * Let’s add layers to our scene. Click on Sprite Renderer > Additional Settings > Sorting Layer > Add Sorting Layer. You should mimic the photo from below. The game will first draw the Background, then Default layer, and then Foreground. (See image below)  
![Layers](https://github.com/matthewshan/Cyber-Run/blob/main/Images/layers.PNG)

    * Then, back at the sprite renderer, set the “Sorting Layer” to Background. In the future, you can also use the “Order in Layer” under the “Sorting Layer” option to define where the object shows up in the scene. (See image below)
![Additional Settings](https://github.com/matthewshan/Cyber-Run/blob/main/Images/addition-settings.png)

6) Now go to the game tab, and resize it to 2960x1440 Landscape (2960x1440). This will account for the largest screen sizes. (See image below)  
![Step 6 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/aspect-game.PNG)

7) Now, upscale the camera to fit with the newly added background. Stretch the image vertically past the camera a bit. This accounts for potential larger screen sizes. Also, make sure that the x/y scale of the image is above 1 each (You can change this in the Inspector Tab). This should be the same case for the Main Camera. (See image below)  
![Step 7 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/resize-cam.png)


### Adding the Player
With our background in place, let's add the player. Remember that our asset for this is the set of 3 ship frames.

8)  Let’s add some animation to our ship. Select all three ship assets by clicking the first one, then holding shift and clicking the third one to select all the assets between them. With all three selected, drag them into the scene editor. A window will appear asking you to save the animation. Name it “player animation” and save it. We decided to save it in a new folder called “Animations” off of our root Assets folder, but you can save it wherever you want.

9) Now that we have our player ship, let’s scale it correctly. Select the ship(3) item from the hierarchy, and rename it to “player” to make sure you know what it is in the future. Then, in the Inspector window on the right, change the all three Scale values in the Transformation component to 0.35. This makes the ship small enough to fit through the gaps we have in mind.  
![Step 9 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/downscale-player.png)

10) With our player now appearing and animating, we need to make it able to experience physics. To do so, we can add two components to the player: a 2D rigid body and a capsule collider. Both can be added via the Add Component button on the Inspector. For the capsule collider, make sure to set the capsule to be horizontal. Rescale the gravity option on the rigid body to 1.0, and edit the collider to fit the ship as best as you can.  (See image below)  
![Step 10 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/player-physics.png)

11) Now we need to add some scripts for the player. Create a new script using the Add Component button, then edit the script by double clicking. Paste the below code into the script, save it and close it. Finally, set the velocity value to 5 in the script’s component window. Feel free to play around with this value to whatever you see fit. (See code and image below)

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour
{
    public float velocity;
    private Rigidbody2D playerBody;

    // Start is called before the first frame update
    void Start()
    {
        playerBody = GetComponent<Rigidbody2D>(); //Get the player's body
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetMouseButtonDown(0)) // Left Click
        {
            playerBody.velocity = Vector2.up * velocity; //Go up by the given velocity
        }
    }
}
```

![Step 11 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/script-player-1.png)

*At this point, we now have our player ship ready to run! Go ahead and click the Play button at the top of the scene editor and try out the movement. The ship should animate with its engine firing, and it will fall with gravity and rise when you click. Next we’ll add the obstacles to avoid.*

### Adding Obstacles
We now have a player able to jump a bit and fall with gravity, but that alone is a pretty boring game. Let's make it more interesting by adding obstacles and enemies to dodge. If you are using our assets, the obstacles will be composed from the building and the enemy will be an animation composed of the three mine images.

12) First, we need to stop the player from going off the top or bottom of the screen. For this, we can add two edge collider components to the Background object. Place them along the top and bottom edges of the screen. *Since our player object has a rigidbody component already, simply creating these colliders is enough to make the top and bottom edges of the screen impassable to the player, so we do not need to make a script to control the interaction of the edge of screen colliders and the player. By choosing not to make any special behavior for the colliders at the top and bottom of the screen, the player will not take damage from hitting the ground, but for our purposes, that is fine. A player who tries to simply sit at the bottom of the screen will eventually be killed by the obstacles we are about to implement, regardless of whether or not contact with the ground hurts the player directly.*

13) Next, let’s start creating our obstacles. 

    * First, we need to set up a building. Drag the building asset into the scene editor. Select it, then in the Inspector, click to add an Edge Collider 2D component. *This will create a line used for collision detection.* 

    * Click and drag the ends of the lines to position them in the bottom left and right corners of the building, then click and drag points along the center of the line to create points in the path the edge follows. We want to match the building closely, but it is not critical to match every detail. 

    * Simply having the edge trace the main structure of the building’s left, top, and right side will do. *We do not need to worry about covering the bottom of the building with the collider, because the player will never touch the bottoms of the buildings anyway.*    

    * Next, at the top of the Inspector pane, select the Tags option and choose to add a new one. Name the new tag Enemy. This will be used later to manage collisions.    

    * Finally, make sure you check the Is Trigger box of the edge collider 2D component (See image below). *This will stop the buildings from acting like solid walls to the player, so they will be able to pass through if they take damage and survive.*   
![Step 13 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/building-edge-collider.png)

14) Now that we have a building with a collider, we want to make a prefab object out of it. This will allow us to easily duplicate it later. To make the building into a prefab, simply click and drag the building object in the Sample Scene’s hierarchy down to the assets window at the bottom of the screen. This will prompt you for a name and location to save the new prefab. We will call ours “building” and save it in the root of our assets folder, but you can choose any name and location you want. (See image below)  
![Step 14 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/building-prefab.png)

15) We now have a building object, but we want our obstacles to be pairs of buildings to mimic the pipe structure of Flappy Bird. Thankfully, with our new building prefab, creating this is quite easy. Create a new object called Obstacle. Under Hierarchy, right click the scene and select Create Empty. Set its transform position values to 0. Then, drag the building prefab from the Assets window into the obstacle object in the hierarchy window. Do this again. This will create two buildings linked under the same obstacle we can manipulate together. 

16) We have most of what we need for the obstacle, but we still need to reposition the buildings to give a gap for the player to fit through. Select one of the two buildings and change the transform component’s y-value until it is above the first building, then change the rotation’s x and y values to 180. We want the player to be able to fit between the buildings, so make sure to change the y-value of the top building to make the gap between them an appropriate size. (See image below)  
![Step 16 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/rotate-top-building.png)

17) We’re almost done with the work of building the obstacle! Now we need a way to track that the player has passed by the obstacle. To implement this, we need to create another edge collider 2D object under the obstacle object. We’ll call this new collider “Gap”. Position the ends of the gap collider so that one end of the line is at the bottom right corner of the bottom building, and position the other end at the top right corner of the top building. This way, no matter where along the obstacle the player is, as they move past the obstacle, they will hit this Gap collider. Add a tag in the same way we did for the Building object. Call this one Score. Lastly, since we don’t want to stop the player when they hit our Gap collider, **make sure you check the Is Trigger box of the Gap collider.** (See images below)  
![Step 17](https://github.com/matthewshan/Cyber-Run/blob/main/Images/gap.png)  
![Step 17](https://github.com/matthewshan/Cyber-Run/blob/main/Images/obstacle-creation.PNG)

18) Let's get the obstacles moving. Add a script to the Obstacle object using the Add Component button in the Inspector. Double-click the new script, and paste in the below code. This will allow the obstacles to move at a rate defined by the speed variable. Save the script and close it. **Make sure the transform position values of the obstacle are all set to 0, otherwise we’ll run into some weird spawning placement later.** *You can now press the Play button at the top of the screen and watch the obstacle move across the screen from left to right.* (See script and image below)

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Obstacle : MonoBehaviour
{
    public int speed = 1;
    // Start is called before the first frame update
    void Start()
    {
   
    }

    // Update is called once per frame
    void Update()
    {
        transform.position += Vector3.left * speed * Time.deltaTime; //Go left by the amount of speed and time passed
    }
}
```
![Step 18](https://github.com/matthewshan/Cyber-Run/blob/main/Images/obstacle-script.png)


19) *We’re finally done making our Obstacle! Now that we have it put together, we want to make a prefab of it. This will allow us to spawn them at will later on.* Click on the Obstacle in the scene hierarchy, drag it down to the Assets window, give it a name, and save it. We chose to name ours “Obstacle” and save it in the root of our Assets folder, but as with the Building prefab, you can name the obstacle whatever you want and save it wherever you want. (See image below)  
![Step 19](https://github.com/matthewshan/Cyber-Run/blob/main/Images/obstacle-prefab.png)  
*For organization purposes, we recommend keeping all the prefabs we create in this tutorial in the same location.*

Note: Feel free to adjust the speed of the obstacles, which should appear as a value in the script component of the obstacle, to whatever you think is appropriate for the player to deal with. Remember that they will have to maneuver through many obstacles in succession, with limited warning on the location of the next gap, so don’t make them move too quickly, but we also want the player to have a challenge, so don’t make them move too slowly. It will be easier to judge what speed you want to use once we have obstacles spawning infinitely, so after we create our obstacle spawner, you may want to mess around with the speed value a bit to figure out what speed you think is appropriate. We will mention this again later, but just remember you can go back and adjust the speed later as you see fit.

### Adding Enemies
We now have a basic, Flappy Bird-esque obstacle to throw at the player, but let’s make things more interesting by adding an enemy that spawns at random and moves up and down. Much of the process of making this will be similar to what we’ve seen before.

20)  Start by selecting some images to use as frames in your animation. We have chosen to make our enemies floating mines that move around. Select all the images you want to use in the animation for the mine and drag them into the scene. This will prompt you for a name and location to save the animation. Again, the exact values of these don’t matter, but to be consistent, we will save it in the Assets folder and call the animation “mineAnimation.” Name the resulting object “mine” as well, and set its tag to Enemy.

21) We now have an animating mine, but we want it to move like the obstacles do. To accomplish this, create a script component for the mine object, and paste the below code into it. This will let it move to the left at a speed of your choosing, which may or may not be the same as the speed of the buildings, and it will cause the mines to drift up and down at a randomly-selected speed to make them more interesting to avoid. (See code below)  
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Mine : MonoBehaviour
{
    public int patrolThreshold; // How long to go up or down
    public int leftSpeed; // The speed at which the mine moves to the left

    private bool isUp = true;
    private float patrolTimer = 0;
    private float upDownSpeed;

    // Start is called before the first frame update
    void Start()
    {
        // Set up/down speed to a random interval
        upDownSpeed = Random.Range(2.0f, 5.0f);
    }

    // Update is called once per frame
    void Update()
    {
        var yMovement = isUp ? Vector3.up : Vector3.down;
        transform.position += ((yMovement * upDownSpeed) + (Vector3.left * leftSpeed)) * Time.deltaTime;

        patrolTimer += Time.deltaTime;

        // Change directions if past threshold
        if (patrolTimer > patrolThreshold)
        {
            isUp = !isUp;
            patrolTimer = 0;
        }
    }
}
```
22) Now that our mine moves and animates, let’s make it hurt the player. We already set the tag correctly, so collisions between it and the player can hurt the player, but we don’t have the mine set up to detect collisions! To fix this, we simply need to add a component to the mine object called a Circle Collider 2D. This works for our mine because it is close to circular, so we are willing to accept a circle as its potential range of collisions, but if you are working with a differently-shaped item, you may want to browse the available collider options to find the one that works best for you. Remember, when in doubt, you can always sculpt an edge collider to fit the shape you want. With a collider component now on our mines, we need to **check the Is Trigger box**. This makes sure that collisions with the mines are treated as we want instead of like physical interactions. Finally, create a prefab out of this mine in the same way we did the Obstacles, by dragging the mine from the scene hierarchy down to the Assets folder and saving it. **Make sure the transform position values of the mine are all set to 0, otherwise we’ll run into some weird spawning placement later.** (See image below)  
![Step 22](https://github.com/matthewshan/Cyber-Run/blob/main/Images/mine-inspect.png)

### Creating the Obstacle Spawner
With our obstacles now created, we need to make infinite iterations of them to populate the endless game. No human is capable of creating that many obstacles. Luckily, we have technology! We can create an object to handle the work of spawning these obstacles for us.

23) Create a new object called ObstacleSpawner. Use the move tool to position the ObstacleSpawner object in the center of the rightmost edge of the screen. Add a script component to the ObstacleSpawner object using the Add Component button. Double-click the script to open it, and paste in the code below. The code has comments to help you understand what it does, but to summarize, it will spawn an obstacle at a random height every fixed amount of time, with a chance to create a mine to patrol in front of the obstacle at a random height. Save the script and close it. Finally, drag the Obstacle prefab into the Obstacle field in the script component in the Inspector and the Mine prefab into the Mine field. (See code and image below)
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ObstacleSpawner : MonoBehaviour
{
    public GameObject obstacle;
    public GameObject mine;
    public float spawnInterval;    
    public float heightVariance;

    private float timer;

    // Start is called before the first frame update
    void Start()
    {
        timer = spawnInterval; // Initialize  the timer
    }

    // Update is called once per frame
    void Update()
    {
        if (timer > spawnInterval) // Check if the timer has reached the specified spawnInterval
        {
            var heightObstacle = new Vector3(0, Random.Range(-heightVariance, heightVariance), 0); // Get a random height to spawn at

            GameObject newObstacle = Instantiate(obstacle); //Creates a new obstacle
            newObstacle.transform.position = transform.position + heightObstacle;
            Destroy(newObstacle, 15); //Destroy the new obstacle after 10 seconds

            // 50% change to spawn a mine in front of the obstacle
            if (Random.Range(0.0f, 1.0f) < .5)
            {
                var heightMine = new Vector3(0, Random.Range(-heightVariance / 2, heightVariance / 2), 0); // Get a random height to spawn at
                GameObject newMine = Instantiate(mine);
                newMine.transform.position = transform.position + heightObstacle + heightMine + new Vector3(-5.5f, 0, 0);
                Destroy(newMine, 15); //Destroy the new obstacle after 10 seconds
            }
            
            timer = 0; //Reset the timer to zero
        }

        timer += Time.deltaTime; //Add to the timer the amount of passed time
    }
}
```  
![Step 20](https://github.com/matthewshan/Cyber-Run/blob/main/Images/obstacle-spawner-script.png)

At this point, you can press the Play button to see the game in action! We now have infinitely spawning obstacles that will move towards the player, but there's some areas you may want to tweak. The ObstacleSpawner may have been positioned off-center, making obstacles spawn in bizarre locations, and the speeds of the obstacles or player may not be what you want them to be. Test different values for the speed of the obstacles and the spawn interval of the obstacle spawner until you find a combination of values you think is appropriate. If you feel the player is not jumping up as much as they should when you click, go ahead and adjust the Velocity value of the player.

### Implementing Health and Score Mechanics
Now that we have the core objects of the game in place, we need to implement health for the player. This will involve making a scoreboard and health display to show health and points.

24) Let's start by setting up our player object to handle the health and score additions. Reopen the player script from earlier, and paste in the following code for the entire file. It has some comments to explain what it does, but in summary, it adds a health variable for later use and makes the player flash when they are hit. It also implements elements needed for moving to a game over display and resetting the game when the player dies. Since we have not implemented those yet, **DO NOT try to run the game** until we complete those. **It will not work.** (See code below)  
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour
{
    // Physics and Game
    public float velocity;
    public GameController game;
    private Rigidbody2D playerBody;
    
    // Health Mechanics
    public int health;
    public int invulnerableTime;
    private float invulTimer = 0;
    private double transparentIndex = 0;

    // Regen Mechanics
    public int regenThreshold = 10;
    public int regenProgress = 0; 

    //Score Mechanics
    public int score;

    // Start is called before the first frame update
    void Start()
    {
        score = 0;
        playerBody = GetComponent<Rigidbody2D>(); //Get the player's body
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetMouseButtonDown(0)) // Left Click
        {
            playerBody.velocity = Vector2.up * velocity; //Go up by the given velocity
        }

        // Check to see if we are currently invulenerable 
        if (invulTimer > 0)
        {
            invulTimer -= Time.deltaTime;

            // Transparent blink code. Basically update every .2 seconds.
            transparentIndex = (transparentIndex + Time.deltaTime) % .4;

            // Check if the invul timer is done and resets variables if so
            if (invulTimer < 0) 
            {
                invulTimer = 0;
                transparentIndex = 0;
            }

            // Updates the object's transparency
            GetComponent<Renderer>().material.color = new Color(1.0f, 1.0f, 1.0f, transparentIndex < .2 ? 1.0f : 0.5f);
        }

    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        // If enemy, decrement health and start the invul timer
        if (collision.gameObject.tag == "Enemy" && invulTimer == 0)
        {
            health--;
            if (health <= 0)
                game.GameOver();

            regenProgress = 0;

            invulTimer = invulnerableTime;
        }

        // If gap, increase the score
        if (collision.gameObject.tag == "Score" && invulTimer == 0)
        {
            score++;

            // Used for regen rules
            regenProgress++;
            if (regenProgress >= regenThreshold)
            {
                health++;
                regenProgress = 0;
                regenThreshold += 5;
            }
        }
    }
}
```

25) Now we want to create a Canvas object to hold our UI information. Create the object, then set its render camera to the main camera. Under the Sorting Layers section, set the canvas to be in the foreground. This will keep the UI elements in front of our other game objects at all times, as they are all set to be the default layer below the foreground. (See image below)  
![Step 25 - Canvas](https://github.com/matthewshan/Cyber-Run/blob/main/Images/canvas.png)

26) Next, add three Text UI Elements by right-clicking Canvas, hovering over the UI Element option, and selecting text. Name one Health, one Score, and the last Regen. Let’s start by setting up the score object. Set its text color to White in the Inspector, then drag it to the top of the canvas, using the automatic guidelines to center it. Do the same for the Health indicator, except put it at the top left, and make its text yellow. Repeat again on the Progress object, but set its text to be blue and place it below the Health text. Set the text of Score to be centered, and set the font to be the one we downloaded earlier. (See image below)  
![Step 26](https://github.com/matthewshan/Cyber-Run/blob/main/Images/score-text.png)

27) Now we need to choose a font for the text. For this, we have found a font on dafont.com. [This link](https://www.dafont.com/vcr-osd-mono.font) will take you to the page to download the font we have selected, but you can use any font you like in your game. Place it in your Assets folder, and drag it into the font window of each text element.

28) Let’s set up the script for the Score text element. Add a script component, and paste the following code into the script. Then drag the player from the scene hierarchy into the script component’s player value in the Inspector. (See image in step 26)
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ScoreText : MonoBehaviour
{
    public Player player;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        GetComponent<UnityEngine.UI.Text>().text = "\tScore:" + player.score.ToString();
    }
}
```

29) We now need to set up the health script too. Add a script component, and paste the following code into the script. Then drag the player from the scene hierarchy into the script component’s player value in the Inspector. (See image in step 26)  
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class HealthText : MonoBehaviour
{
    public Player player;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        GetComponent<UnityEngine.UI.Text>().text = "\tHealth:" + player.health.ToString();
    }
}
```

30) For the final text element, the progress to the next heal, we can set it up the same way we did the other two. Add a script component, and paste the following code into the script. Then drag the player from the scene hierarchy into the script component’s player value in the Inspector. (See image in step 26)  
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RegenText : MonoBehaviour
{
    public Player player;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        GetComponent<UnityEngine.UI.Text>().text = "\tRegen:" + player.regenProgress.ToString() + "/" + player.regenThreshold.ToString();
    }
}
```

31) Now that we have some displays for the scores, we need to implement a game controller to stop and start the game as needed. Create a new object called GameController. Add a script component to it, and double-click the script to open it. Paste the code below into the file, save it, and close it. Drag the GameController object into the game field in the Player object’s script component in the Inspector. (See code and image below)  
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class GameController : MonoBehaviour
{
    public GameObject gameOverCanvas;

    // Start is called before the first frame update
    void Start()
    {
        gameOverCanvas.SetActive(false);
        Time.timeScale = 1;
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    public void GameOver()
    {
        gameOverCanvas.SetActive(true);
        Time.timeScale = 0;
    }

    public void Restart()
    {
        gameOverCanvas.SetActive(false);
        SceneManager.LoadScene(0);
    }
}
```

![Step 31 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/controller-to-player.png)

32) Let’s create the Game Over screen. This will be another canvas. Create the object and name it GameOverCanvas. Set its render camera to the main camera. Under the Sorting Layers section, set the canvas to be in the foreground. Add a script component, and paste the following code into the script. We also need to provide this canvas to the game controller we created in the previous step. Select the GameController object, then drag the GameOverCanvas from the scene hierarchy to the GameOverCanvas field in the Script section of the Inspector window. (See images and code below)  
![Step 32](https://github.com/matthewshan/Cyber-Run/blob/main/Images/GameOverCanvas.png)

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GameOverScript : MonoBehaviour
{

    public GameController game;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetMouseButtonDown(0)) // Left Click
        {
            game.Restart();
        }
    }
}
```

![Canvas to Controller](https://github.com/matthewshan/Cyber-Run/blob/main/Images/GameOverCanvas-to-controller.png)

33) Add a UI Text Element to the GameOverCanvas. Name it GameOverText. Center it on the screen. Drag the font we downloaded earlier into the Font section, and make the text size large enough to fill most of the screen. Set its text to Game Over in the Inspector. No script is needed for this text element. (See image under step 34)


34) Add a UI Text Element to the GameOverCanvas. Name it ContinueText. Center it on the screen, just below our GameOverText element. Drag the font we downloaded earlier into the Font section. Set its text to ![Tap to Continue] in the Inspector. No script is needed for this text element. (See image under step 34)  
![Step 33 - 34](https://github.com/matthewshan/Cyber-Run/blob/main/Images/GameOverCanvas-scene.png)

We now have the game just about finished! We can move, dodge obstacles, heal by dodging obstacles consistently, and when we run out of health, a game over screen is shown and the player can click to continue. Next, we'll put in one more finishing touch of polish: music.

### Adding Music
Our game is now functional, but it's completely silent. Let's add some music to make things more interesting.

35) Let’s add some background music. The music you use can come from anywhere (assuming you have the rights to use the song), but we have chosen to use Electron by Teknoaxe, which was available to download for free. To add music, create a new Audio Source object. Drag the file for the song you want to use into the component, set it to loop, and adjust the volume as needed. Depending on the permissions of the song you have chosen, it may be wise to credit the artist directly in your game. We have decided to do this with another text element on our canvas, created in the same way as the others, with the text “Now Playing: Electron by teknoaxe.”  
![Step 35 - Audio](https://github.com/matthewshan/Cyber-Run/blob/main/Images/audio.png)  
![Step 35 - Credit](https://github.com/matthewshan/Cyber-Run/blob/main/Images/credit.png)  

Congratulations! Your game is now done! All we need to do is build it for Android devices, but there's a couple things we want to do first to help our game's display adapt to being on a mobile device.

### Configuring for Mobile Devices

36) Let's start by stretching out the background image horizontally. This will help it accommodate phones with larger screens by ensuring our background image covers the full length of the screen.

37) Next, we need to set the canvas to scale with the size of the screen. Select both our canvases, and in the canvas scaler portion of the Inspector, select the UI Scale Mode “Scale with Screen Size”. Set Screen Match Mode to “Match Width Or Height”, and set the ratio to 0.5, as shown below. We recommend you play around with your canvas items to get it just right again. (See image below)  
![Step 37 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/canvas-stretch.png)

38) Since we’ve designed the game in a landscape format, we want to prevent the game from being forced into portrait mode. We can accomplish this by setting the default orientation to Landscape Right. This is done as we build the project. Click on the File menu > select Build Settings > Player Settings button, Under Player, look for the Resolution and Presentation pane. Expand it, then set the default orientation to Landscape Right. (See image below)  
![Step 38 Image](https://github.com/matthewshan/Cyber-Run/blob/main/Images/mobile-settings.png)

39) Let’s add an icon for our game to represent it on a mobile device's home screen. From our Player Settings, find the Icon pane, expand it, click on the Adaptive Icon, and drop in the images you’d like to use as an icon. You’ll need to select one for both the foreground and background. (See image below)  
![Step 39 Images](https://github.com/matthewshan/Cyber-Run/blob/main/Images/icon-step.png)

That's it for Unity! All we need to do now is build the project and run it!

### Building the Project

40) Finally, to build the project, exit the Player Settings window, returning to the Build Settings window. Make sure Android is selected on the right side, and click Build. This will open a prompt for you to save an .apk file. This is the file we use to run the app. Save it wherever you want and give it a name. We decided to call ours “Cyber Run”, but any name will work. Once this file is built, just open it, either with Android Studio or by transferring it to your Android device. This will let you run the game you’ve made. (See image below)  
![Step 40](https://github.com/matthewshan/Cyber-Run/blob/main/Images/build.png)

## Final Thoughts
Throughout this tutorial, we have learned how to build an Android app game through Unity. We worked with a range of Unity features, including the inbuilt tools for scene design, object creation, colliders, triggers, and C# scripts. Using those features, and a version of Unity with Android build support, we were able to create a modified version of Flappy Bird with custom created graphics and new mechanics. When it came time to create an app out of our project, Unity gave us all the tools we needed to build the project into an app, allowing us to launch it onto either an emulator or an actual Android mobile device.

Although we chose to make a game based on Flappy Bird in this tutorial, the techniques covered in this tutorial are applicable for any Unity game. If you can build it in Unity, this tutorial will help you understand what modifications to make to allow your game to run on an Android device. If you are new to Unity, this guide covers several basic features that are essential to many Unity applications, and leaves plenty of room to make modifications to develop the game of your dreams.

Now that you are finished with this tutorial, you may be looking to expand on your game-making skills. If so, we recommend looking at some of the tutorials available on Unity’s [website](https://learn.unity.com/tutorials). It has countless tutorials available for free to show you how to do just about anything you could want to do in Unity. If you’d like to expand on our Cyber Run app specifically, then we recommend adding such mechanics as power ups to provide more health and temporary invincibility, making the mines we added move in more interesting patterns than simply up and down, and adding more varied enemy types. All of these can be done with the techniques covered in this tutorial, plus a little knowledge of C# coding.

If you’d like to learn more about developing games specifically for Android, we recommend taking a look at Android’s developer page for games, available [here](https://developer.android.com/games). This has information on developing games for Android, including such subjects as scaling your game for multiple sizes of screens, adding Google account integration, and tracking statistics about your game once it has launched. We chose to focus this tutorial on Unity since it is easily available for free and has a wide range of tools, but you may prefer to develop your game in Unreal Engine or another platform. If that is the case, you can find information on how to do so on Android’s developer page.

We hope you found this tutorial useful, and wish you luck in your future app development endeavors!
