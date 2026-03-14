# Thank you for purchasing Travington's Lightsabers Remastered by UncleTyrone!
This system has been massively enhanced to support both **R6/R15** avatar types in the same server and is **fully mobile** compatible with touch controls! This guide will go over installation and setup for things such as animations and whitelists in order for the system to work properly.

## 1. Animation Installation
Greetings! First things first you want to head to ``ServerStorage > AnimationsToUpload`` where all of the animations in the entire game are located. This is where you will be publishing your animations from.

Then head to ``StarterPlayer > StarterPlayerScripts > Plugins > Animate`` and  you will find both **"AnimationsR6"** and **"AnimationsR15"**. I highly recommend uploading both in the same experience so you will want to essentially move to an animation ID in the list and then replace it with the same animation from the ServerStorage directory you opened before. Make sure R6 goes with R6 and vice versa. You will want to right click on the corresponding animation file (not the keyframes inside) and select **"Save / Export"** and then **"Save to Roblox"** from the context menu. Select the creator of the animation such as yourself or a group, and then publish it to that creator. Make sure the creator matches the creator of your experience. Then select **"Copy ID"** after it's done publishing and this is the ID you will use to replace the corresponding one in the script.

You want to repeat this for every line in both ``AnimationsR6`` and ``AnimationsR15`` scripts beneath the Animate plugin.

### Example:
``AnimationsToUpload > AnimationsR6 > Single > IdleOne`` is uploaded and the ID is pasted into the **"IdleOne"** field in the ``Animate > AnimationsR6`` script.

## 2. CoreAnimations Installation
Similar the previous section, you will want to head to the ``AnimationsToUpload > CoreAnimations`` folder where you will be publishing your animations from.

Then head to ``ReplicatedStorage > CoreAnimations > Animations`` and you will find the corresponding animations which you will want to set the **"AnimationID"** to your newly published animation from the CoreAnimations folder mentioned previously. This process matches what you did before, but you are setting configurable animation values instead of script values.

## 3. Audios / Music
As of right now, I am currently in the process of uploading all audios to the public marketplace so that you will not need to be granted permissions to use them manually. However as it currently stands, I still have to manually grant your experience permission to use them which involves me copying your experience ID into each audio (Which also requires edit permissions on the experience to do so)

### Lightsaber Audios
If you head to the ``ServerStorage > LightsaberModule`` ModuleScript, you can CTRL + F for **"checkSounds()"** which will take you to the function where all audios are listed for the lightsabers. You can determine different saber types by heading into any lightsaber tool and checking its **"Core"** script for the saber type number being communicated to the LightsaberModule. It will match the saber type checks in the audios.

## 4. Whitelists
Head to the ``ServerScriptService > Scripts > ToolHandler`` script and you will find the whitelist for granting tools, as well as the testing variable to disable called **"GiveEveryPlayerAllTools"** because you wouldn't leave that enabled unless you were a mad man like me. You can also grant lists of tools to gamepasses here!

### Full Sphere Shields
Head to the ``ServerStorage > LightsaberModule`` ModuleScript and CTRL + F for **"group"** and here you will find the whitelist for granting a "special shield" to users or groups or whomever you please. It is a full sphere shield as opposed to a half sphere.

### LightsaberCustomization / CharacterCustomization
Head to ``ReplicatedStorage > Assets`` and you will find both **"LightsaberCustomization"** and **"CharacterCustomization"** GUIs and inside of each is a LocalScript named the same as their parent GUI. These two LocalScripts each have a **"specialPeople"** whitelist at the top of them defining people who are granted access to everything. Then also inside each script below the whitelist, is a variablel named **"MakeEveryPartFreeForTesting"** which you can disable so that you can use devproducts and gamepasses accordingly.

Inside ``ReplicatedStorage > Examples`` you will find **"DevProduct"** and **"Gamepass"** which are both integer values that accept their according ID from the ROBLOX marketplaceservice. You can find both the **"LightsaberCustomizationParts"** and **"CharacterCustomizationOptions"** beneath ``ReplicatedStorage > CustomizationParts``

### LightsaberCustomization / LightsaberCustomizationParts
The section hierarchy for LightsaberCustomizationParts is as follows ``Parts / OtherParts > Type > Part`` and inside of each part you will find DevProducts already setup which you can relink, delete entirely, or do with as you please. You cannot use Gamepass values for lightsaber customization, only developer products.

Inside the **"LightsaberCustomization"** LocalScript you can CTRL + F and search for both **"IsInGroup"** and **"UserOwnsGamePassAsync"** in order to find the whitelist examples for granting custom parts through groups or gamepasses.

### CharacterCustomization / CharacterCustomizationOptions
The section hierarchy for CharacterCustomizationOptions is as follows ``Race > Feature > Type`` and inside of each type you can copy and paste Gamepass values for character customization parts. You cannot use DevProducts for character customization, only gamepasses.

## 5. Customization
### CustomizationBackgrounds
Beneath ``ReplicatedStorage > Assets`` you will find both **"LightsaberCustomizationBackground"** and **"CharacterCustomizationBackground"** which you can temporarily move to the workspace in order to view and edit at your own disposal. Try not to break any important objects required by the scripts. There's an optional LightsaberForge model in the Assets folder you could try swapping out as well.

### Leveling System
Beneath the ``ServerScriptService > Scripts > LevelingModule`` ModuleScript you will find the **"rewardsConfig"** which determines what levels you earn tools or parts at. If you're technical, you can modify the **"MAX_LEVEL"**, **"INITIAL_XP_NEXT"**, and **"XP_INCREMENT"** values. But please be careful to not break leveling.

### AnimationsModule
Beneath the ``ServerStorage > AnimationsModule > core_client`` ModuleScript and CTRL + F to search for **"groupId"** you will find two optional group locks that you can enable for the **"DC Meditate"** and **"HC Meditate"** which will allow any member higher than the rank you set. If you don't set a rank it will allow all group members.

### Customization Commands
Beneath the ``StarterPlayerScripts > Scripts > ChatSystem`` LocalScript you will find the WorldFilters used for the two different commands that trigger both lightsaber and character customizations.

### RankTags
Beneath the ``StarterPlayerScripts > Scripts > RankTags`` LocalScript you will find the diffrent GroupIDs for different divisions. Remember that if you remove the RankTags you also lose the health, stamina, parry stamina, and jump cooldown displays. These systems will however still continue to operate just fine so feel free to adjust this script or integrate its logic for displaying those values into your own code.

### Topbar Menu
Beneath the ``StarterPlayerScripts > Scripts > MenuHandler`` LocalScript you will find the list of music assetids for the background playlist (which is shuffled automatically) and you can also CTRL + F and search **"setImage"** for the various image assets used. It is a very robust topbar system.

### MapScripts
Beneath ``ServerScriptService > MapScripts`` you will find the **"LavaHandler"** which controls lava on the map. You can remove this script if you plan to copy these systems to another map.

### Webhooks / Codes
Beneath the ``ServerScriptService > Scripts > PurchaseDataHandler`` script you will find **"codes"** with an example for a redeemable code. You will also find **"webHookLink"** and **"webHookActive"** which will enable a webhook that announces when people purchase saber parts, when saber parts are granted via admin commands, as well as when parts are granted from redeemed codes. These events are also announced in the server chat by default.

# Thank you for installing and choosing to use this saber system! It means a lot to me and I hope you endorse your friends to also choose this system. I chose not to obfuscate this code with kindness, so it would mean the world to me if you chose not to redistribute my work to others. Peace!