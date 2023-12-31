# Unit Animations

We have made two versions of the sprite sheet system. They each have advantages and disadvantages. 

## Version 1

This version is best for **simple sprites**. Each frame must have a lot of blank space around it. Additionally, the frame should have all of the character's weapons and effects on the frame. Some sheets have these as separate frames. Below is an example of a sprite sheet that would work well for this animation version.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/c8a9c3a8-f783-4d52-b58a-0fa2c5b8262a)

> Burny Gang!

This is good for the first system because it has 9 total frames and each has a lot of space around it. When choosing this system, ask yourself if you can draw a rectangle of the same size around each frame. If yes, this may be a good option. There is one exception to this rule though. If the sprite moves (e.g. takes a step, teleports) during any frame, ensure that you still have enough room. To give the illusion of movement, you have to move your "Rectangle" a slight amount.

> This will take some time to understand. If you don't get it yet, just ignore it! It may look a little strange, but it can always be changed later.

Let's implement one of these for our example. You don't have to follow along, but read it carefully. This will come in handy at some point. This unit is already implemented as ID 43 if you want to see the finished result.

Version 1 uses "Rectangles", officially referred to as `Atlas Textures`. We need a folder to store each frame. I will create a folder called `AtlasFrames`. Next, I will create a new resource of type `AtlasTexture`. The name can be anything you want, but we try to follow the below naming scheme:

* Attack Animation: A1, A2, A3...
* Idle Animation: I1, I2, I3...
* Travel Animation: T1...
* Shadow: S1...

As stated above, these are optional. However, it can help to identify them at a glance. Burny has a simple animation, but many units do not.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/7f40a2b3-d2dc-4294-9d8a-9fcd2339caad)

Add the sprite sheet to the `Atlas` Property.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/9d347a95-4aa9-49cb-bbbf-92951e133e5a)

Next, click the "Edit Region" button. Draw your rectangle around the frame. As a reminder, each frame must be the same size to prevent weird effects in battle. A good practice is to choose an "anchor point", where part of the frame (e.g. the foot) is always in the same position for every rectangle. Save the rectangle and continue with this process for each frame. The results of this example can be seen in the Unit folder `43`.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/2fe4bfea-193b-4127-b150-14f7316c065d)

Burny ends up with the following Atlas Textures:

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/00613707-9246-4cb9-b531-c602e719e8f6)

By default, the animation version is 1. You don't need to set it on the unit.

## Version 2

> If you decide to use this version, you **must** set `Animation Version` to 2 on the unit resource!

Version 2 is more complicated, but allows for full customization. Instead of using an Atlas Texture, we will use a third party program to export frames as individual files. My personal favorite program for this is [Pixelorama](https://orama-interactive.itch.io/pixelorama). It is free and open source, as well as built with the Godot Engine! You can use any image editor including Photoshop, Gimp, and others. The only requirement is that you can export each file as a transparent PNG.

This is more work than the first option, but there is a reason why this is necessary for some units. Unlike Burny, many units are in "parts". For example, the Vargas (unit 1) sprite sheet has Vargas the Unit separate from Vargas's sword.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/672e416e-9a64-464d-bd1d-1b74d50f1723)

We will cover linking the equipment to the unit in a lower section, but that is not the problem. The issue is that we can't form a rectangle of the same size around each of the swords. They would cut into each other which would produce weird effects in battle. Additionally, the "Jump" effect requires a tall rectangle. If we set that as the max size, our other rectangles would be cutting into each other.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/ff4c8b97-bc48-4b1b-9b1b-e6a9a7524fa1)

To solve this problem, we will use Pixelorama (or any other tool) and export each frame as a separate file.

### Pixelorama Basics

> This is a very brief section. This unit is already in game so you don't have to do this step. You can copy the files from Unit 99 if you wish.

- Hold the space bar down and move the mouse to pan around the project.
- You can have two tools at a time, one for each button on the mouse. Your left one should be the Movement tool and the right should be a selection tool of your choice.

Load the sprite sheet into Pixelorama as a new project.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/dab21c97-7045-41d9-a6fa-77501013aba7)

Find the largest **width and height** of any combined sprite. They do not have to be in the same sprite. Create a new project with those dimensions plus a little bit extra space. If the unit moves or teleports during a frame, consider adding more space so you can have them move. My unit has the below max dimensions (seen on the right).

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/eaf5b77e-f0e2-4ba0-baa9-ca6b4946afca)

Once the new project is created, begin copying each frame over. You will need to select the frame, and press CTRL+C to copy it. Paste it CTRL+V on the new project. Once pasted, create a new frame. I suggest that you go in order of the spritesheet. They are usually aligned to their real animations.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/c2151336-9582-4842-8865-b0f364aaf364)

As with the previous animation system, you should choose an anchor point and make sure that each frame is in the same position. Since my unit is mostly stationary, I will choose its claw. You can enable Onion-skinning on the bottom right to see the previous frame.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/376a5b8b-1efd-4dda-a9b9-bafc93fc70c0)

Continue to add each frame. You should use the anchor points for the base character, but any effects or equipment can be added anywhere. For an easier process later, add each related item in the same position.

Once you have all the frames added, export the project. You will need to export twice. The first will export each frame as an individual file. The destination should be a new folder called `Frames` in the folder with your unit.

The second is the spritesheet itself. It should be exported to the same directory of your new unit.

> General naming conventions can apply here. Spritesheets are unit_anime_DATAID and Frames use the same as the above section.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a4f188f6-4cc5-494d-96ad-0bde5b89b820)

Once the files are exported, return to Godot. You can close your pixel editor.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/b865723c-a147-44ad-b3b7-c5ddee7fbd6a)
> Note that I renamed the individual frames with their corresponding animation. This is optional, but useful. IX is idle, AX is attack, EAX is an attack effect, EAB is an attack effect, and S1 is the shadow.

## Adding Animations

Now that we have the files, we can begin to add them to our animation system. Create a new Resource of type Sprite Frames. Give it a name of `unit_sp_10081`.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/002d6bcf-91fd-4e86-960e-45c7c06861d0)

Open it. This will show the sprite frames menu. Create the following animations. Every unit must have these animations to be playable.

- Idle
- Attack
- Wait

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/90c2239c-2d11-49ff-bb4a-400c1f77c30f)

My example has several extra animations. Don't worry about them yet.

Open the Idle animation. Load in the 4 idle frames. I've named them I1, I2, I3, and I4. Make sure they are imported in the right order.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/44e1b923-d21f-48f4-ad0b-e4d7a8e1be49)

We will need to set the FPS (frames per second) value. The general rule is to use the same FPS as the amount of imported frames for the animation. Since we have 4 frames, I'll use 4 FPS. **Idle animations must loop!**

Continue this process for the attack frames. There should be a total of 6 frames. Set it to 7 FPS. Optionally, you may adjust the FPS if you feel it looks better faster or slower. **Attack animations must not loop!**.

The Wait animation requires a single blank frame. Set it to 1 FPS and have it loop. Save the Resource. Drag the Sprite Sheet to the Sprite Sheet property on the unit.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/21e734df-d267-463c-a980-fe9ca7809d27)

## Testing Our Animation

We have a dedicated scene for this purpose. Search for the `field_unit_test` scene and open it. Set the Unit property on the root node to be our new unit `99.tres`. Save your changes.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/4163c73d-c69e-4178-b8ab-539b755ffa17)

Load the edited scene. This is this the Action Start icon.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/228df9f6-b7a5-4042-98ff-3784a0007e81)

You should see your unit and the empty scene. You should be able to attack. Once the attack is over, the unit will return to its original position.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/ff8167a0-6364-4de2-8732-f04ee95460a8)

There are a few areas that may cause errors. First, ensure that the unit has a sprite sheet (Don't forget to save!). Second, ensure that the sprite sheet has the required animations. They have to be spelled right (including capitalization). Thirdly, check that the attack animation doesn't loop, the Idle loops, and the Wait animation loops. Wait should have 1 FPS, but the others may vary. Finally, check that you **set the correct animation version on the unit**. If you used version 2, it must be set manually!

### Animation Equipment

> You may need a reference to the real animations. This [Youtube Playlist](https://www.youtube.com/playlist?list=PLsnvewLtPGlMPw6yLtfaq-5pD6LRCO-Ib) has nearly all of the base game content. If you want to see a specific animation, use the [Brave Frontier Library](https://www.bravefrontier.jp/library/bf1/bf1_list.php). It has many of required resources.

Our animations work in their current state, but the fire charge up and fire blast are not showing. They are not "part of" the unit, but they still need to be added. We call these frames "Equipment". There are 3 types of equipment:

- Idle Equipment: Only shows during Idle
- Attack Equipment: Only shows during Attack
- Travel Equipment: Only shows during Travel animations. Our unit doesn't have a travel animation, so this isn't a requirement.

Let's add the Idle equipment first. This is the shadow. Create a new animation called Shadow. Since this is an idle type animation, it **should loop**. Import the shadow frame `S1`. I will set the FPS to 1 since there is only one frame.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/0cba5e7e-d843-4e00-8018-621b6401dd3e)

Equipment is not detected automatically. We have to add it to the unit. Open the unit resource. Scroll to the Char (Idle) Equipment array. Add a single item. Right-click on the now-empty slot and choose "Char Equipment". This will create it for us. Open the equipment.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/808294ef-b9c7-4c70-b2cf-d9a652b7b53b)

It will show 2 properties. The first is the name. This must match the name of the equipment animation. Enter `Shadow`. Next, open the frames array. This allows us to specify the **exact** position of the equipment on a **per-frame** basis! Since we only have 1 frame, add one frame to the array. Right-click on the now-empty frame and create a new Equipment frame. Open it.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/c469ca20-e520-45f4-9b87-a81e6a22d355)

Save the resource. Open the test scene again. You will notice that the shadow is not in the right position. Not only is it too high, it is also in-front (above z-index) of the unit. You can fix that by changing its position in the equipment frame to be `X=0, y = 20`. Note that the Y-axis is reversed. Positive numbers move the item down and negative numbers move it up. Set the Z-index to be -1. Save and reload the project. The shadow will be in the right place.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/50152c43-d5bb-42a8-8eec-95946020d9e3)

Modified Result

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/edcb996c-a9d2-4dba-a1c6-b1eb3b78f1ad)

If you received an error, check that the name matches exactly. Also ensure that you have the same number of frames in the animation and Equipment array. They have to match.

### Attack Equipment

> Cool man, but where is the FIRE???????????

We can also add equipment for attacks. We know that the unit has a "Charge Up" effect and then a "Blast" effect. Create those *two* animations and add their frames. A very important requirement is that the number of attack frames matches the attack equipment frames. If they don't, it will crash.

We will focus on the "charge up" effect first. I've added the effect frames **and an empty frame**. This is because the Attack animation has 7 frames. We only had 6 of the effect. You can adjust the order if the frames if you want to. Set the FPS to be the same as the attack animation (7).
![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/452df935-fb4e-4647-9dce-ec89d4635151)

As before, we must add this to the unit. Open the attack equipment property on the resource. Add an item to the array and set it's name property to be `FireChargeEffect` (or whatever you called yours). It must match exactly. Next, enter its positional arguments. Ours lined up perfectly without any adjustments, but you can make some if you want to.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/1f208def-f010-4ca2-a851-e4b3b61f7241)

Save and test the animation. If you have errors, check the name and frame count. The attack equipment animation **must not loop**.

This will add the first effect. However, we still need the blast effect. Repeat the above process. Add the animation, add the equipment frame, link them, and adjust their position if necessary. Note that even if you don't need any position adjustments, you must still have a blank `EquipmentFrame` for each frame.

The final adjustment to attacks is to add another Shadow animation. Previously, we added one to the Idle equipment. This is removed when we leave the Idle state. Sadly, we cannot re-use it. This is because using an animation that loops in an attack animation would cause issues. Each attack would add an additional layer of equipment since the previous one never finished.

Create an animation called "ShadowAttack". It should have **7** frames and **must not loop**. Each frame will be the exact same shadow as the one from the original animation. Add it to the attack equipment.

At this point, the unit should be playable. Don't be discouraged if you are still having problems! Keep trying, and if you are still stuck, create an issue. We will try to respond when we have time.

https://github.com/aMytho/brave-frontier-godot/assets/58316242/eb10c477-c132-4e2c-a88b-bbd5dce4cc60

Note: The above video had some extra tricks covered in the [next section](https://github.com/aMytho/brave-frontier-godot/wiki/Animations-(Extra-Info)). If you've made it this far, take a break! This is a ton of information to work through.