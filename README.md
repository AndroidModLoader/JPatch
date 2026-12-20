<img width="360" height="111" alt="image" src="https://github.com/user-attachments/assets/065c5cd1-e14e-4a26-93b1-dc0541b8abb4" />

# What am i?
 I am a little mod that wants to fix your game!

 Currently i can fix those things:

### ***GTA:VC v1.12***
<details>
<summary><strong>Since v1.11.0</strong></summary>

 - Bringing back missing render states with the fog
 - Bring back crouching
 - Fixed simulation speed
 - Bumped a limit of static shadows!
 - Fixed physical objects push force
 - Fixed vehicles turn damping on high FPS
 - Game feels more alive by adding more NPCs
 - "Please Rate The Game" window is removed
 - Removed "Shop" from the game menu
 - **Fix broken models loading**: PC models are no more broken!
 - Keep game's alpha testing active
 - Fixed rare ped speech
 - Melee attack scanner using all positions now
 - Detached bonnet no longer use door physics
 - Fix big gun's muzzle flash rotation
 - Fixed buildings brightness
 - Game no more boosts contrast!
 - Restore pickup blinking
 - Horizon background darkness fix
 - Restored cinematic camera
 - Restored pinch camera zooming
 - Fix wheelie not working with buttons
 - Fixes a little rotations that are skipped for entities
 - Fix friction between peds
 - Fix running melee attacks not hitting peds
 - Fix cars and bikes losing grip after an unrelated skid, `FixWheelGripAfterSkid`
 - Fix rockets accelerating too quickly at high FPS, `FixRocketAccelerationHighFPS`
 - Fix boat steering, braking and reverse response at high FPS, `FixBoatInputsHighFPS`
 - Fix planes leveling their wings too aggressively at high FPS, `FixPlaneRollStabilityHighFPS`
 - SilentPatch: Play the equipped weapon's sound during drive-bys, `SP_FixDriveByWeaponSound`
 - Preserve the equipped weapon's reload delay during drive-bys, `FixDriveByReload`
 - SilentPatch: Give script-issued weapons one round when the script specifies zero, `SP_FixScriptWeaponAmmo`
 - Restore tear gas damage to the player and mission characters and scale damage with elapsed time, `FixTearGasDamage`
 - SilentPatch: Keep SWAT, FBI and Army roadblock officers using their issued weapons, `SP_FixRoadblockCopWeapons`
 - SilentPatch: Use the target's elevation for vehicle pursuit routes, `SP_FixVehicleChaseHeight`
 - Fix loose vehicle doors swinging and damping too quickly at high FPS, `FixDoorSwingHighFPS`
 - Fix overheated engines losing health too quickly at high FPS, `FixEngineFireDamageHighFPS`
 - SilentPatch: Keep wrecked vehicles from exploding again after the driver leaves, `SP_FixVehicleDoubleExplosion`
 - SilentPatch: Reset emergency dispatch timers, post-rain effects, free resprays and mission ped ranges on game restart, `SP_FixGameRestartState`
 - Texture caches and IMG archives have true 4 GB support, `Fix4GFiles`
</details>
 
<details>
<summary><strong>Since v1.10.1</strong></summary>

 - An ability to use 4 fingers!
 - Increased rendering buffer size
</details>

<details>
<summary><strong>Since v1.9.1</strong></summary>

 - mrx.enginner: Fix Xclipse using DXT (without even supporting it)
</details>
 
<details>
<summary><strong>Since v1.9</strong></summary>

 - A small optimisation for hashing functions (slightly speed ups loading)
 - **A fix for 1.12 crash**
</details>

<details>
<summary><strong>Since v1.8.1</strong></summary>

 - Fixing drunk camera on high FPS
</details>
 
<details>
<summary><strong>Since v1.8</strong></summary>

 - GLAlphaFunc mod is now included (fixing a crash on Huawei phones)
 - Fixed boat speed on high FPS
 - Fix wheels rotation speed on high FPS
 - Fix car slowdown on high FPS
 - Fix heli rotor rotation speed on high FPS
 - Streaming distance fix (it's incomplete!)
 - Wide coronas/sprites fix
 - RE3: Fix R* optimization that prevents peds to spawn
 - RE3: Road reflections
 - Fix traffic lights
 - Bringing back a framelimiter (may be inaccurate)
 - Water texture scrolling speed fix on high FPS
 - Clouds rotating speed on high FPS (it is few times faster than it should be)
 - Bringing back the fake crater from explosion
 - Allows the game to choose Extra6 component on a vehicle when created
 - Corona sprites draw distance is 3 times bigger (partially, traffic lights do work)
 - Static light shadows (from traffic lights, poles and more) draw distance is 3 times bigger
 - Correct render flag for Dodo Banner (does it work?)
 - FX particles draw distance scaler (default is x2.5)
 - Now it's possible to remove ZERO's from money text
 - 44100Hz audio support without a mod "OpenAL Update"
 - Sound reflections and reverb near walls are back (PC "Dynamic Acoustic Modeling"), `AudioReverb`
</details>
 
### ***GTA:VC v1.09***
**Planned/TODO (not ready or broken now)**
 - Not sure, maybe timer-related bugs in save files

<details>
<summary><strong>Since v1.11.0</strong></summary>

 - Bringing back missing render states with the fog
 - Bring back crouching
 - Fixed simulation speed
 - Fixed physical objects push force
 - Fixed vehicles turn damping on high FPS
 - Game feels more alive by adding more NPCs
 - "Please Rate The Game" window is removed
 - Removed "Shop" from the game menu
 - **Fix broken models loading**: PC models are no more broken!
 - Keep game's alpha testing active
 - Fixed rare ped speech
 - Melee attack scanner using all positions now
 - Detached bonnet no longer use door physics
 - Fix big gun's muzzle flash rotation
 - Fixed buildings brightness
 - Game no more boosts contrast!
 - Restore pickup blinking
 - Horizon background darkness fix
 - Fixes a little rotations that are skipped for entities
 - Fix friction between peds
 - Fix running melee attacks not hitting peds
 - Fix cars and bikes losing grip after an unrelated skid, `FixWheelGripAfterSkid`
 - Fix rockets accelerating too quickly at high FPS, `FixRocketAccelerationHighFPS`
 - Fix boat steering, braking and reverse response at high FPS, `FixBoatInputsHighFPS`
 - Fix planes leveling their wings too aggressively at high FPS, `FixPlaneRollStabilityHighFPS`
 - SilentPatch: Play the equipped weapon's sound during drive-bys, `SP_FixDriveByWeaponSound`
 - Preserve the equipped weapon's reload delay during drive-bys, `FixDriveByReload`
 - SilentPatch: Give script-issued weapons one round when the script specifies zero, `SP_FixScriptWeaponAmmo`
 - Restore tear gas damage to the player and mission characters and scale damage with elapsed time, `FixTearGasDamage`
 - SilentPatch: Keep SWAT, FBI and Army roadblock officers using their issued weapons, `SP_FixRoadblockCopWeapons`
 - SilentPatch: Use the target's elevation for vehicle pursuit routes, `SP_FixVehicleChaseHeight`
 - Fix loose vehicle doors swinging and damping too quickly at high FPS, `FixDoorSwingHighFPS`
 - Fix overheated engines losing health too quickly at high FPS, `FixEngineFireDamageHighFPS`
 - SilentPatch: Keep wrecked vehicles from exploding again after the driver leaves, `SP_FixVehicleDoubleExplosion`
 - SilentPatch: Reset emergency dispatch timers, post-rain effects, free resprays and mission ped ranges on game restart, `SP_FixGameRestartState`
 - Texture caches and IMG archives have true 4 GB support, `Fix4GFiles`
</details>
 
<details>
<summary><strong>Since v1.10.1</strong></summary>

 - An ability to use 4 fingers!
 - Increased rendering buffer size
</details>

<details>
<summary><strong>Since v1.9.1</strong></summary>

 - mrx.enginner: Fix Xclipse using DXT (without even supporting it)
</details>

<details>
<summary><strong>Since v1.9</strong></summary>

 - A small optimisation for hashing functions (slightly speed ups loading)
</details>

<details>
 <summary><strong>Since v1.8.1</strong></summary>

 - Fixing drunk camera on high FPS
</details>

<details>
<summary><strong>Since v1.8</strong></summary>

 - GLAlphaFunc mod is now included (fixing a crash on Huawei phones)
 - Now it's possible to remove ZERO's from money text
 - 44100Hz audio support without a mod "OpenAL Update"
 - Sound reflections and reverb near walls are back (PC "Dynamic Acoustic Modeling"), `AudioReverb`
</details>

<details>
<summary><strong>Since v1.7</strong></summary>

 - FX particles draw distance scaler (default is x2.5)
</details>

<details>
<summary><strong>Since v1.5.1</strong></summary>

 - Bringing back a framelimiter (may be inaccurate)
 - Water texture scrolling speed fix on high FPS
 - Fixed incorrect physics target (fixes small physical glitches with the vehicles, but also probably creates some)
 - Clouds rotating speed on high FPS (it is few times faster than it should be)
 - Allows the game to choose Extra6 component on a vehicle when created
 - Bringing back the fake crater from explosion
 - Correct render flag for Dodo Banner (does it work?)
 - Corona sprites draw distance is 3 times bigger (partially, traffic lights do work)
 - Static light shadows (from traffic lights, poles and more) draw distance is 3 times bigger
 - Bumped a limit of static shadows!
 - Fixing a crash of "Unprotected" APK (FLA bug)
</details>

<details>
<summary><strong>Since v1.5</strong></summary>

 - Vertex Weights
 - Fixed boat speed on high FPS
 - Fix wheels rotation speed on high FPS
 - Fix car slowdown on high FPS
 - Fix heli rotor rotation speed on high FPS
 - Streaming distance fix
 - Wide coronas/sprites fix (this fix is disabled if you have ViceSkies v1.0)
 - RE3: Fix R* optimization that prevents peds to spawn
 - RE3: Road reflections
 - Fix traffic lights
</details>

### ***GTA:SA v2.10 (64-bit)***
<details>
<summary><strong>Since v1.11.1</strong></summary>

 - Fixes for previous JPatch version
 - Breakable object gibs are not day-lit at night
 - Fixed pool balls physics
</details>

<details>
<summary><strong>Since v1.11.0</strong></summary>

 - rx: Rhino now has fully functional lights
 - SilentPatch: two-players mode fixes
 - SilentPatch: restore weather ped replies
 - SilentPatch: Re-enable CJ's turf takeover cheer speech contexts
 - SilentPatch: Re-enable speech contexts for girlfriends and shopkeepers
 - SilentPatch: Set up taunts against Triads, Rifa, DNB, fixed LSV
 - Sounds, dialogues and radio are not restarting from the beginning after unpausing
 - SWAT peds are sliding down the heli rope instead of falling instantly
 - Fix heli rotor rotation speed on high FPS
 - Fix vehicle dampings on high FPS
 - Fix scripted searchlight movement on high FPS, `FixSearchlightHighFPS`
 - Fix falling glass spinning too fast on high FPS, `FixFallingGlassHighFPS`
 - Fix scripted object rotation on high FPS, `FixHighFPSOpcode034D`
 - Fix boat brake and reverse response on high FPS, `FixBoatBrakeHighFPS`
 - Fix mission clock drift on high FPS, `FixOnscreenTimerHighFPS`
 - Fix gang war countdown drift on high FPS, `FixGangWarTimersHighFPS`
 - Fix stunt jump camera timing on high FPS, `FixStuntJumpTimerHighFPS`
 - Fix wheelie, stoppie and two-wheel record timing on high FPS, `FixStuntRecordTimersHighFPS`
 - Preserve fractional drowning damage at high FPS, `FixDrowningDamageHighFPS`
 - Fix overheated engines losing health too quickly at high FPS, `FixEngineFireDamageHighFPS`
 - Fix knockdown recovery timing on high FPS, `FixKnockdownTimerHighFPS`
 - Fix objects disappearing behind translucent vehicle meshes, `FixVehicleAlphaDepth`
 - SilentPatch: Fix reverse throttle speeding up nitrous recharge, `SP_FixNitrousReverseRecharge`
 - SilentPatch: Fix wrecked vehicles exploding again after the driver leaves, `SP_FixVehicleDoubleExplosion`
 - SilentPatch: Stop biker cops shooting after the chase ends, `SP_FixBikerCopDriveBy`
 - SilentPatch: Stop ambient police helicopters from making recruited gang members flee during missions, `SP_FixRiotHelicopterPanic`
 - SilentPatch: Prevent softlocks in Sweet's Girl and Mountain Cloud Boys, `SP_FixMissionSoftlocks`
 - SilentPatch: Keep recruited gang members' radar blips after gang wars, `SP_FixGangWarFriendlyBlips`
 - Fix damage being applied to the wrong parts when vehicles collide, `FixCollisionDamagePiece`
 - Fix missing burglary house markers and interior links, `FixBurglaryHouseMarkers`
 - SilentPatch: Prevent unrelated vehicles from being impounded when a vehicle slot is reused, `FixImpoundGarages`
 - SilentPatch: Restore vehicle bombs and their ownership from garages, `SP_FixStoredCarBombs`
 - Gamepad map panning now should reach map edges on wider screens
 - Slightly more peds around
 - Camera photos are saved again (to the phone's Pictures/GTA San Andreas)
 - Game performs a **BETTER** game saving. This might fix save files corruption
 - Sprayable weapons now follow the camera pitch
 - Lock-on feature is now possible with fists/melee weapons
 - Game should now have a full mouse+keyboard support, `MouseFix`
 - Mixtape: user tracks on radio station 12 (Android/media/`com.rockstargames.gtasa`/Mixtape or Media/Mixtape or Music/Mixtape)
 - Reverb in interiors and underwater is back (PC audio zones), `AudioReverb`
 - Radio bass EQ is back (car stereo upgrade, per-vehicle radio EQ), `RadioBassEQ`
 - Engine at high FPS: engine force after gear shifts, rev sound and top gear engine note no longer run faster, `FixEngineHighFPS`
 - Various CPU usage fixes
 - Texture streaming should be slightly faster
 - Added mouse steering for aircrafts and regular vehicles
 - Fix shadows appearing between sun and entity
 - Objects do receive shadows now
 - Fix opcode 08F8 that still shows "Updated stats" pop-up no matter what
 - PC-like Hydra nozzles: no autopilot, toggled by a button
 - Manual landing gears for planes
 - Shadow does not disappear in water
 - Shadow does not disappear when entering a vehicle
 - Fixed a silence after new track starts, endless silence when no next track was queued
 - Texture caches and IMG archives have true 4 GB support, `Fix4GFiles`
 - Ported multiple fixes from v2.00:
   - Rotor blur *by Peepo*
   - VitaPort: Fixed cheats hashtable
   - Force the game's inner check always return that we have only touch (disabled by default)
   - SCM fix by JuniorDjrr for "IsPedDead" (broken sometimes?)
   - ImprovedStreaming: preloading, memory freeing
   - Helis/Planes can now fly higher
   - Jetpack can now fly higher
   - Smaller grenades collision
   - Fixed bikes generator at driving school (for new save file!!!)
   - Boat radio antenna animation
   - MixSets: Crouch with any weapons
   - Do not use bias in shaders, probably makes the game faster
   - Car generators in an interior now work properly
   - Fix for the wrong position (from the beta) of Bravura in a mission "You've Had Your Chips"
   - Sprint button after aiming and dropping to the water is always visible
   - MixSets: Hostile gangs
   - Fixed peds are not speaking closer to the game end
   - Bring back a missing shoot button on S.W.A.T.
   - MTA: Disable setting the occupied's vehicles health to 75.0f when a burning ped enters it
   - re3: Fix a little mistake by R\* in AskForObjectToBeRenderedInGlass
   - Lower threads sleeping timer
   - BengbuGuards: Player's plane won't disappear after it explodes
   - MTA: Fix slippery floor
   - Static shadows are moved to the ground a bit
</details>

<details>
<summary><strong>Since v1.10.1</strong></summary>

 - Since SocialClub was buried, it was also removed from the game
 - PC-like camera that does not move behind you all the time!
 - Fixed an issue where bushes would suddenly switch to dark mode
 - A support for HiRes roadsign font textures
 - An ability to walk while first-person aiming is active (like on PC: camera, sniper rifle)
 - Fix camera zoom is not that big
 - Improved Inversed Kinematics for character's feet
 - Increased rendering buffer size
 - Entities are now fading out before disappearing like on PC!
</details>

<details>
<summary><strong>Since v1.10.0</strong></summary>

 - "Select Steering mode" doesnt appear every new game!
 - A bit smoother Boat control
 - An ability to use 4 fingers!
 - An ability to aim using gyroscope
 - Some settings now support SAUtils
 - SilentPatch: Revert leftover GTA III code making Securicars very fragile against the player
 - SilentPatch: Drugged up GSF members will now correctly play a dialogue line refusing to join CJ's gang when the player tries to recruit them
</details>

<details>
<summary><strong>Since v1.9.1</strong></summary>

 - Fixing colored vehicle lights when we have vehiclelights texture in multiple TexDBs
 - Fixes vehicle's turning speed at high FPS
 - Along with ForceDXT, ForceETC and ForcePVR been added
 - mrx.enginner: Fix Xclipse using DXT (without even supporting it)
 - Fully fixed UV animations (UVAnim)
 - Stop criminals screaming when they run away from cops
 - **AFK/Idle camera!**
 - Fixed broken characters sizes in menu with FPS enabled
</details>

<details>
<summary><strong>Since v1.9</strong></summary>

 - A small optimisation for textures loading speed (hashing function)
 - Fixed crazy vehicle shaking (swinging chassis) on high FPS
 - SilentPatch: Fixed an AI issue where enemies became too accurate after the player had been in the car earlier
 - SilentPatch: Bilinear filtering for license plates
 - SilentPatch: Don't clean the car BEFORE Pay 'n Spray doors close
 - SilentPatch: Spawn lapdm1 (biker cop) correctly if the script requests one with PEDTYPE_COP
 - SilentPatch: Fix the logic behind exploding cars losing wheels
 - Allow more wheels to be exploded instead of only ONE RANDOM
 - SilentPatch: Disable building pipeline for skinned objects (like parachute)
 - A little mistake by WarDrum related to holding a finger on widgets (thanks AliAssassiN!)
 - Fixed cutscene FOV (disabled by default, incomplete, black borders are better?)
 - A fix for possible crash from GetCompositeMatrix (might be useless)
 - Streaming memory is buffed now
 - re3: Correct clouds rotating speed
 - re3: Free the space for an object by deleting temporary objects from pool if not enough space
 - FixRadar: Radar outline is not forced to be in pure black color
 - B1ack_Wh1te: Entering the bike from the front no more misplaces CJ on the Z axis
 - SilentPatch: Fixing hierarchy typos in vehicle models
 - Fix a little mistake that doesnt let player to use jetpack if he's from 0.0 to 1.0 HP
 - SilentPatch: Extra animations for planes
 - B1ack_Wh1te: Fix the rear van doors not being properly special cased in GetPositionToOpenCarDoor
 - MTA: Extra air resistance's rotation for entities on high FPS
 - SilentPatch: Fixed weapons rendering when looking through the windows
 - SilentPatch: Passengers comment driving over peds
 - Bob El Aventurero: Fix CJ clones spawning
 - SilentPatch: Streaming memory bug fix
 - Peds are catching fire when they're in a source
 - Fixed fading in entities at max reflection settings (fixes Rhino wheels and not only)
</details>

<details>
<summary><strong>Since v1.8.1</strong></summary>

 - SilentPatch: Impound garages
 - SilentPatch: Bigger mirror quality on medium-high settings
 - Fixed a glitch with the timer on high FPS
 - Allowes gang wars to have a wanted level (like on PC)
 - Fixing drunk camera on high FPS
 - When headlights are active, the windows are no longer transparent from one side
 - Returned back the game logic related to player aiming at peds
 - Now the game shuts opened doors at high speeds with high FPS
 - HUD colors are not brighter anymore
 - Water color fix (from SkyGFX)
 - Dont burn player that are driving burning BMX
 - Enabled CJ's clothes response to the wind in some vehicles
</details>

<details>
<summary><strong>Since v1.8</strong></summary>

 - Able to skip "drive" (tripskip)
 - Fixed "collideable" particles such as gunshells (reversed from FxsFuncs)
 - GLAlphaFunc mod is now included (fixing a crash on Huawei phones)
 - RLEDecompress crash is fixed! (allocates more memory)
 - Fixes some stupid nearclipping issues that are caused by WarDrum's dirty hands
 - Fixes that some data in CollisionData is not being set to zero
 - Fixes a little Rockstar mistake with coronas rendering
</details>

<details>
<summary><strong>Since v1.7.3</strong></summary>

 - Not only airplanes but also trains and boats have shadows
 - If car is far enough, shadow will be classic (instead of NO SHADOWS)
 - An experimental fix for crazy cruising speed for vehicles
 - Some other issues are fixed now... duh
</details>

<details>
<summary><strong>Since v1.7.2</strong></summary>

 - Another crash fix... I hate myself... *facepalm*
 - A count of max loading screens can be changed now (default is 7)
 - Probably fixed walking AND aiming on high FPS
 - Fixed water cannons (firetruck/S.W.A.T.) on high FPS
 - An experimental fix of 034E opcode (move object) on high FPS
 - FramerateVigilante: Fixed physical objects push force
 - MTA: Increase intensity of vehicle tail light corona
 - MTA: Thrown projectiles throw more accurately
 - Fixed red marker cannot be placed on the right side of the screen
 - VitaPort: Fixed Heli/Plane camera
 - An ability to remove FOV-effect while driving a car (NoVehicleFOVEffect, not applied by default)
 - MTA: Disable GTA vehicle detachment at rotation
 - Now all airplanes have shadows
 - **Cars (only cars because of a limit)** now have a bigger shadow draw distance
</details>

<details>
<summary><strong>Since v1.7.1</strong></summary>

 - Goddamn static light shadows from PC!
 - Bumped a limit of static shadows!
 - Static light shadows (from traffic lights, poles and more) draw distance is 3 times bigger
 - Fix accidentally broken "Colorpicker widget". I am sorry.
</details>

<details>
<summary><strong>Since v1.7</strong></summary>

 - **Fix broken Swimming Speed Fix** (bruh)
 - CJ is now able to exit vehicle without closing the door (https://github.com/AndroidModLoader/JPatch/issues/28)
 - Removed "Please rate the game" message
 - Removed IDE flag "ExtraAirResistance"
 - Implement NoRadioCuts
 - Sprinting on any surface is allowed
 - Fix traffic lights
 - Adjustable detailed water draw distance (known as water quadrant fix)
 - PC-like money in HUD (disabled by default)
 - **Climb-dying glitch SHOULD be fixed**
 - RE3: Road reflections
 - Tell the game we allow it to create more peds
 - Tell the game we allow it to create more cars
 - re3: Fix R\* optimization that prevents peds from spawn
 - Fuzzy seek (the game does not load useless data from audio)
 - 44100Hz audio support without a mod "OpenAL Update"
 - Fixed emergency vehicles (FixStreamingDistScale)
 - Fixed an annoying glitch with colorpicker in Tenderfender
 - The camera is not rotating like a crazy when mouse/keyboard is connected (thanks AliAssassiN!)
 - The camera buffer is getting properly cleared. This is fixing "ghosting" underworld (thanks AliAssassiN!)
 - Lamppost coronas are now rotating like on PS2
 - Directional sunlight on entities (vehicles, peds)
 - CJ is no longer breathing with his ass underwater
 - FX particles draw distance scaler (default is x2.5)
 - Fixed coronas stretching while the weather is foggy
 - BengbuGuards: Second siren is now working
 - Weapon spread fix
 - Disable a flag to allow shadows to be drawed on all surfaces
 - Fix a little mistake that doesnt let player to crouch if he's from 0.0 to 1.0 HP
 - Vehicle sun glare
 - No minimap in interiors
 - Fixed green textures (moved from SkyGFX Mobile)
 - **Radar streaming should be fixed**
 - Allow license plates to render on all vehicles
 - Show muzzle flash for the last bullet
 - Vehicles license plates now random
 - "You have worked out enough for today, come back tomorrow!" glitch is fixed
 - Michelle dating fix
 - Parachute landing animation fix
 - Unused detonator animation is working
 - Taxi lights are activated
 - Fix Adjustable.cfg sizes lowering on smartphones with an aspect ratio bigger than 16:9 (has a lil glitch with x position shifting)
 - Classic CJ's shadow
 - FramerateVigilante: CarSlowDownSpeedFix
 - Skimmer Plane can be properly get out of water
 - Cinematic camera when double tapping the camera mode switch button
 - re3: Make cars and peds to not despawn when you look away
 - Dont kill peds when jacking their car, monster!
 - Fixed ped animation after being attacked with parachute (inspired *by Alexander Polyak*)
 - Cloud saves can be disabled (NOT disabled by default)
 - Always drawable wanted stars (disabled by default)
 - Better ForceDXT
 - Fix wheels rotation speed on high FPS
 - Reflections are now centered on a camera instead of *player's neck*
 - Reflections are now bigger in quality (1024x1024 instead of default 512x512 at **max quality**)
 - Fixed a small FX system leakage when using custom effects mod
</details>

<details>
<summary><strong>Since v1.6.1</strong></summary>

 - A fix for vehicle's entering task (thanks AliAssassiN!)
 - **Wrong vehicle parts colors (thanks B1ack_&_Wh1te and AliAssassiN!)**
 - Planes now have a toggleable smoke/dust (thanks BengbuGuards!)
 - Falling star is now not a black line
 - BengbuGuards: Implement jetpack hover button, also "lockable"
 - Fixing a wrong value in carcols.dat (a mistakenly placed dot instead of comma, # 98 malachite poly)
 - Automatical streaming memory buff if not enough for the game
 - Fix planes generation coordinates (will partially fix planes that are crashing in front of a player)
 - Fix JPatch crash after CJ dies :(
</details>

<details>
<summary><strong>Since v1.6</strong></summary>

 - Colored zone names are back
 - Sand/Dust particles from bullets are limited because they are creating a lot of lag
 - CJ magnetting to stealable objects only when very close
 - Moved save pickup in Madd Dogg's Mansion
 - Moved a bribe to the broken bridge from SF building
 - Moved a rifle pickup outside of the SF Stadium wall
 - CJ no more can drop JetPack while he's in air
 - CJ can leave any vehicle at high speeds
 - Weapon penalty clean-up when CJ dies
 - **A fix for 2.10 crash (thanks fastman92!)**
 - A fix for vehicle's entering task (thanks AliAssassiN!)
 - Fixed wall behind the fog (only for default shaders!)
 - Remove stupid specular from peds
</details>

<details>
<summary><strong>Since v1.5.1</strong></summary>

 - **Crosshair should be placed at the correct place**
 - Aiming with Country Rifle is now in 3rd person
</details>

<details>
<summary><strong>Since v1.5</strong></summary>

 - Animated textures (UVAnim)
 - Vertex Weights
 - Swimming speed
 - Fixed sky multitude (a glitch on high speeds)
 - Fix rear lamps using the wrong damage state, including vehicles with a single tail light, `FixCarsBacklightLightState`
</details>
 
### ***GTA:SA v2.00***
**Planned/TODO (not ready or broken now)**
 - FoodEatingFix by JuniorDjjr
 - Doubled the directional light sources on models (to match the PC version) <- Shaders thingo :(
</details>

<details>
<summary><strong>Since v1.11.1</strong></summary>

 - Fixes for previous JPatch version
 - Breakable object gibs are not day-lit at night
 - Fixed pool balls physics
</details>

<details>
<summary><strong>Since v1.11.0</strong></summary>

 - rx: Rhino now has fully functional lights
 - SilentPatch: two-players mode fixes
 - SilentPatch: restore weather ped replies
 - SilentPatch: Re-enable CJ's turf takeover cheer speech contexts
 - SilentPatch: Re-enable speech contexts for girlfriends and shopkeepers
 - SilentPatch: Set up taunts against Triads, Rifa, DNB, fixed LSV
 - Sounds, dialogues and radio are not restarting from the beginning after unpausing
 - Fix vehicle dampings on high FPS
 - Fix scripted searchlight movement on high FPS, `FixSearchlightHighFPS`
 - Fix falling glass spinning too fast on high FPS, `FixFallingGlassHighFPS`
 - Fix scripted object rotation on high FPS, `FixHighFPSOpcode034D`
 - Fix boat brake and reverse response on high FPS, `FixBoatBrakeHighFPS`
 - Fix mission clock drift on high FPS, `FixOnscreenTimerHighFPS`
 - Fix gang war countdown drift on high FPS, `FixGangWarTimersHighFPS`
 - Fix stunt jump camera timing on high FPS, `FixStuntJumpTimerHighFPS`
 - Fix wheelie, stoppie and two-wheel record timing on high FPS, `FixStuntRecordTimersHighFPS`
 - Preserve fractional drowning damage at high FPS, `FixDrowningDamageHighFPS`
 - Fix overheated engines losing health too quickly at high FPS, `FixEngineFireDamageHighFPS`
 - Fix knockdown recovery timing on high FPS, `FixKnockdownTimerHighFPS`
 - Fix objects disappearing behind translucent vehicle meshes, `FixVehicleAlphaDepth`
 - SilentPatch: Fix reverse throttle speeding up nitrous recharge, `SP_FixNitrousReverseRecharge`
 - SilentPatch: Fix wrecked vehicles exploding again after the driver leaves, `SP_FixVehicleDoubleExplosion`
 - SilentPatch: Stop biker cops shooting after the chase ends, `SP_FixBikerCopDriveBy`
 - SilentPatch: Stop ambient police helicopters from making recruited gang members flee during missions, `SP_FixRiotHelicopterPanic`
 - SilentPatch: Prevent softlocks in Sweet's Girl and Mountain Cloud Boys, `SP_FixMissionSoftlocks`
 - SilentPatch: Keep recruited gang members' radar blips after gang wars, `SP_FixGangWarFriendlyBlips`
 - Fix damage being applied to the wrong parts when vehicles collide, `FixCollisionDamagePiece`
 - Fix missing burglary house markers and interior links, `FixBurglaryHouseMarkers`
 - SilentPatch: Prevent unrelated vehicles from being impounded when a vehicle slot is reused, `FixImpoundGarages`
 - SilentPatch: Restore vehicle bombs and their ownership from garages, `SP_FixStoredCarBombs`
 - Gamepad map panning now should reach map edges on wider screens
 - Slightly more peds around
 - Camera photos are saved again (to the phone's Pictures/GTA San Andreas)
 - Game performs a **BETTER** game saving. This might fix save files corruption
 - Sprayable weapons now follow the camera pitch
 - Lock-on feature is now possible with fists/melee weapons
 - Game should now have a full mouse+keyboard support, `MouseFix`
 - Mixtape: user tracks on radio station 12 (Android/media/`com.rockstargames.gtasa`/Mixtape or Media/Mixtape or Music/Mixtape)
 - Reverb in interiors and underwater is back (PC audio zones), `AudioReverb`
 - Radio bass EQ is back (car stereo upgrade, per-vehicle radio EQ), `RadioBassEQ`
 - Engine at high FPS: engine force after gear shifts, rev sound and top gear engine note no longer run faster, `FixEngineHighFPS`
 - Various CPU usage fixes
 - Texture streaming should be slightly faster
 - Added mouse steering for aircrafts and regular vehicles
 - Fix shadows appearing between sun and entity
 - Objects do receive shadows now
 - Fix opcode 08F8 that still shows "Updated stats" pop-up no matter what
 - PC-like Hydra nozzles: no autopilot, toggled by a button
 - Manual landing gears for planes
 - Shadow does not disappear in water
 - Shadow does not disappear when entering a vehicle
 - Fixed a silence after new track starts, endless silence when no next track was queued
 - Texture caches and IMG archives have true 4 GB support, `Fix4GFiles`
</details>

<details>
<summary><strong>Since v1.10.1</strong></summary>

 - Since SocialClub was buried, it was also removed from the game
 - PC-like camera that does not move behind you all the time!
 - Fixed an issue where bushes would suddenly switch to dark mode
 - A support for HiRes roadsign font textures
 - An ability to walk while first-person aiming is active (like on PC: camera, sniper rifle)
 - Fix camera zoom is not that big
 - Improved Inversed Kinematics for character's feet
 - Increased rendering buffer size
 - Entities are now fading out before disappearing like on PC!
</details>
 
<details>
<summary><strong>Since v1.10.0</strong></summary>

 - "Select Steering mode" doesnt appear every new game!
 - An ability to use 4 fingers!
 - An ability to aim using gyroscope
 - Some settings now support SAUtils
 - SilentPatch: Revert leftover GTA III code making Securicars very fragile against the player
 - SilentPatch: Drugged up GSF members will now correctly play a dialogue line refusing to join CJ's gang when the player tries to recruit them
</details>

<details>
<summary><strong>Since v1.9.1</strong></summary>

 - Fixing colored vehicle lights when we have vehiclelights texture in multiple TexDBs
 - Fixes vehicle's turning speed at high FPS
 - Along with ForceDXT, ForceETC and ForcePVR been added
 - mrx.enginner: Fix Xclipse using DXT (without even supporting it)
 - Stop criminals screaming when they run away from cops
 - Fixed broken characters sizes in menu with FPS enabled
</details>

<details>
<summary><strong>Since v1.9</strong></summary>

 - A small optimisation for textures loading speed (hashing function)
 - Fixed crazy vehicle shaking (swinging chassis) on high FPS
 - SilentPatch: Fixed an AI issue where enemies became too accurate after the player had been in the car earlier
 - SilentPatch: Bilinear filtering for license plates
 - SilentPatch: Don't clean the car BEFORE Pay 'n Spray doors close
 - SilentPatch: Spawn lapdm1 (biker cop) correctly if the script requests one with PEDTYPE_COP
 - SilentPatch: Fix the logic behind exploding cars losing wheels
 - Allow more wheels to be exploded instead of only ONE RANDOM
 - SilentPatch: Disable building pipeline for skinned objects (like parachute)
 - FixRadar: Radar outline is not forced to be in pure black color
 - B1ack_Wh1te: Entering the bike from the front no more misplaces CJ on the Z axis
 - SilentPatch: Fixing hierarchy typos in vehicle models
 - Fix a little mistake that doesnt let player to use jetpack if he's from 0.0 to 1.0 HP
 - SilentPatch: Extra animations for planes
 - B1ack_Wh1te: Fix the rear van doors not being properly special cased in GetPositionToOpenCarDoor
 - MTA: Extra air resistance's rotation for entities on high FPS
 - SilentPatch: Fixed weapons rendering when looking through the windows
 - SilentPatch: Passengers comment driving over peds
 - SilentPatch: Streaming memory bug fix
 - Peds are catching fire when they're in a source
 - Fixed fading in entities at max reflection settings (fixes Rhino wheels and not only)
</details>

<details>
<summary><strong>Since v1.8.1</strong></summary>

 - SilentPatch: Impound garages
 - SilentPatch: Bigger mirror quality on medium-high settings
 - Fixed a glitch with the timer on high FPS
 - Allowes gang wars to have a wanted level (like on PC)
 - Fixing drunk camera on high FPS
 - When headlights are active, the windows are no longer transparent from one side
 - Returned back the game logic related to player aiming at peds
 - Now the game shuts opened doors at high speeds with high FPS
 - HUD colors are not brighter anymore
 - Water color fix (from SkyGFX)
 - Enabled CJ's clothes response to the wind in some vehicles
</details>

<details>
<summary><strong>Since v1.8</strong></summary>

 - Able to skip "drive" (tripskip)
 - Fixed "collideable" particles such as gunshells (reversed from FxsFuncs)
 - GLAlphaFunc mod is now included (fixing a crash on Huawei phones)
 - Fixes some stupid nearclipping issues that are caused by WarDrum's dirty hands
 - Fixes that some data in CollisionData is not being set to zero
 - Fixes a little Rockstar mistake with coronas rendering
</details>

<details>
<summary><strong>Since v1.7.3</strong></summary>

 - Not only airplanes but also trains and boats have shadows
</details>

<details>
<summary><strong>Since v1.7.2</strong></summary>

 - Little fixes for previous JPatch fixes
 - An ability to remove FOV-effect while driving a car (NoVehicleFOVEffect, not applied by default)
 - Now all vehicles have shadows (Trains, some airplanes and etc)
 - **Cars (only cars because of a limit)** now have a bigger shadow draw distance
</details>

<details>
<summary><strong>Since v1.7</strong></summary>

 - CJ is now able to exit vehicle without closing the door (https://github.com/AndroidModLoader/JPatch/issues/28)
 - Fix wheels rotation speed on high FPS
 - Reflections are now centered on a camera instead of *player's neck*
 - Reflections are now bigger in quality (1024x1024 instead of default 512x512 at **max quality**)
 - Fixed FX distance multiplier (caused a glitch, reworked)
</details>

<details>
<summary><strong>Since v1.6.1</strong></summary>

 - Unused detonator animation is working
 - Improved AND fixed Dynamic Streaming Memory
 - Fixed a crash from **"Wrong vehicle parts colors"** fix
 - A fix for vehicle's entering task (thanks AliAssassiN!)
 - Fix planes generation coordinates (will partially fix planes that are crashing in front of a player)
</details>

<details>
<summary><strong>Since v1.6</strong></summary>

 - Falling star is now not a black line
 - Jetpack hovering is now "lockable"
 - Planes now have a toggleable smoke/dust (thanks BengbuGuards!)
 - **Wrong vehicle parts colors (thanks B1ack_&_Wh1te and AliAssassiN!)**
 - The camera is not rotating like a crazy when mouse/keyboard is connected (thanks AliAssassiN!)
 - The camera buffer is getting properly cleared. This is fixing "ghosting" underworld (thanks AliAssassiN!)
 - A little mistake by WarDrum related to holding a finger on widgets (thanks AliAssassiN!)
</details>

<details>
<summary><strong>Since v1.5.1</strong></summary>

 - Fixed a small FX system leakage when using custom effects mod
 - Rewrote cheats hashes, check **GTASA_CHEATS.md** file for more info
 - BengbuGuards: Implement jetpack hover button
 - **AFK/Idle camera!**
</details>

<details>
<summary><strong>Since v1.5</strong></summary>

 - BengbuGuards: Second siren is now working
 - BengbuGuards: Player's plane won't disappear after it explodes
 - CJ is no longer breathing with his ass underwater
 - Directional sunlight on entities (vehicles, peds)
 - Lamppost coronas are now rotating like on PS2
 - Vehicles license plates now random
 - Car generators in an interior now work properly
 - "You have worked out enough for today, come back tomorrow!" glitch is fixed
 - Fixing a wrong value in carcols.dat (a mistakenly placed dot instead of comma, # 98 malachite poly)
 - Inverse swimming controls to dive/go up (to match PC version)
 - Fix for the wrong position (from the beta) of Bravura in a mission "You've Had Your Chips"
 - Michelle dating fix
 - Stealth kill with a knife does NOT require to be crouched anymore (as on PC)
 - RLEDecompress crash is fixed! (allocates more memory)
</details>

<details>
<summary><strong>Since v1.4.3</strong></summary>

 - Fixed coronas stretching while the weather is foggy
 - SCM fix by JuniorDjrr for "IsPedDead" (broken sometimes?)
 - Fixed water physics (includes swimming speed fix)
 - Sprint button after aiming and dropping to the water is always visible
 - Parachute landing animation fix
 - FX particles draw distance scaler (default is x2.5)
 - Boat radio antenna animation
 - MixSets: Crouch with any weapons
</details>

<details>
<summary><strong>Since v1.4.2.2</strong></summary>

 - Fixed wall behind the fog (use default shaders!)
</details>

<details>
<summary><strong>Since v1.4.2.1</strong></summary>

 - Fixed broken CrosshairFix after v1.4.2, fix for Country Rifle
 - Changed the values of CrosshairFix so it's more correct
 - Fixed the Country Rifle camera in 3rd person
</details>

<details>
<summary><strong>Since v1.4.2</strong></summary>

 - Removed "Please rate the game" message
 - Removed IDE flag "ExtraAirResistance"
 - Implement NoRadioCuts
 - Smaller grenades collision
 - MTA: Fixed a glitch with projectiles (see https://github.com/multitheftauto/mtasa-blue/issues/1123)
 - MTA: Fix slippery floor (improved in v1.4.3)
 - Allow license plates to render on all vehicles
 - Fix a little mistake that doesnt let player to crouch if he's from 0.0 to 1.0 HP
 - Show muzzle flash for the last bullet
 - Disable a flag to allow shadows to be drawed on all surfaces
 - Weapon spread fix
</details>

<details>
<summary><strong>Since v1.4.1</strong></summary>

 - Better ForceDXT
 - Vehicle sun glare
 - Wet roads reflections
</details>
 
<details>
<summary><strong>Since v1.4</strong></summary>

 - Finally fixed BuffDistForLightCoronas!
 - Fixed peds are not speaking closer to the game end
 - Always draw wanted stars (disabled by default)
 - Rotor blur *by Peepo*
 - Cloud saves can be disabled (NOT disabled by default)
 - Always drawable wanted stars (disabled by default)
 - Fixed PED preloading (for Improved Streaming, disabled by default)
 - A count of max loading screens can be changed now (default is 7)
 - Sprinting on any surface is allowed
 - Camera/Sniper zooming is faster and can be adjusted to be even faster!
 - Minimal FOV for Camera is adjustable (default is 70, set it to 90 or bigger if you need "fish eye" in a camera)
</details>

<details>
 <summary><strong>Since v1.3</strong></summary>

 - VitaPort: Fixed cheats hashtable
 - Cheats can now be entered using keyboard
 - Fix save loading crash (may work... no save with that glitch :( )
 - Fix Adjustable.cfg sizes lowering on smartphones with an aspect ratio bigger than 16:9 (has a lil glitch with x position shifting)
 - Taxi lights are activated
 - No minimap in interiors
 - PC-like money in HUD (disabled by default)
 - Aiming with Country Rifle is now in 3rd person
 - Force the game's inner check always return that we have only touch (disabled by default)
 - Fixed ped animation after being attacked with parachute (inspired *by Alexander Polyak*)
 - MixSets: Hostile gangs
 - Adjustable detailed water draw distance (known as water quadrant fix)
 - Peepo: Traffic lights fix
</details>
 
<details>
 <summary><strong>Since v1.2.4</strong></summary>

 - Corona sprites draw distance is 3 times bigger
 - Static shadows are moved to the ground a bit
 - **Radar streaming should be fixed**
 - **Climb-dying glitch SHOULD be fixed**
 - Do not use bias in shaders, probably makes the game faster
 - Re-fixed emergency vehicles disappearing
 - Fixed bikes generator at driving school (for new save file!!!)
 - **Crosshair should be placed at the correct place**
</details>
 
<details>
 <summary><strong>Since v1.2.3</strong></summary>

 - Goddamn static light shadows from PC!
 - Bumped a limit of static shadows!
 - Fixed green textures (moved from SkyGFX Mobile)
 - Static light shadows (from traffic lights, poles and more) draw distance is 3 times bigger
</details>
 
<details>
 <summary><strong>Since v1.2.1</strong></summary>

 - Remove stupid specular from peds
 - Include objects in checks of FindGroundZ functions (may fix opcode 02CE after using 0107)
 - Automatical streaming memory buff if not enough for the game
 - Fixed an annoying glitch with colorpicker in Tenderfender
 - ImprovedStreaming: Preload LODs (causes the game to freeze for a few seconds)
 - ImprovedStreaming: Preload animations (disabled by default)
 - ImprovedStreaming: Unloading of unused entities
</details>
 
<details>
 <summary><strong>Since v1.2</strong></summary>

 - Give more space for opcodes 038D+038F
 - Lower threads sleeping timer
 - Dont kill peds when jacking their car, monster!
 - Colored zone names are back
 - Tell the game we allow it to create more peds
 - Tell the game we allow it to create more cars
 - re3: Fix R\* optimization that prevents peds from spawn
 - re3: Make cars and peds to not despawn when you look away
 - re3: Do not remove locked cars
 - re3: Correct clouds rotating speed
 - re3: Multiple instances of semaphore fix (may be not working or useless)
 - re3: Fix a little mistake by R\* in AskForObjectToBeRenderedInGlass
 - re3: Free the space for an object by deleting temporary objects from pool if not enough space
</details>
 
<details>
 <summary><strong>Since v1.1.5</strong></summary>

 - Hotfix of experimental fix of 034E opcode
 - Classic CJ's shadow
 - FramerateVigilante: CarSlowDownSpeedFix
 - FramerateVigilante: HeliRotorIncreaseSpeed
</details>
 
<details>
 <summary><strong>Since v1.1.4</strong></summary>

 - Hotfix of Skimmer plane
</details>
 
<details>
 <summary><strong>Since v1.1.3</strong></summary>

 - Bring back a missing shoot button on S.W.A.T.
 - Fuzzy seek (the game does not load useless data from audio)
 - Fixed water cannons (firetruck/S.W.A.T.) on high FPS
 - An experimental fix of 034E opcode (move object) on high FPS
 - FramerateVigilante: Fixed physical objects push force
 - VitaPort: Fixed Heli/Plane camera
</details>
 
<details>
 <summary><strong>Since v1.1.2</strong></summary>

 - Skimmer Plane can be properly get out of water (XMDS)
 - Streaming memory is buffed now
 - Helis/Planes can now fly higher
 - Jetpack can now fly higher
 - 44100Hz audio support without a mod "OpenAL Update"
 - MTA: Disable GTA vehicle detachment at rotation
</details>
 
<details>
 <summary><strong>Since v1.1.1</strong></summary>

 - Dont burn player that are driving burning BMX
 - A fix for possible crash from GetCompositeMatrix (might be useless)
 - Cinematic camera when double tapping the camera mode switch button
 - MTA: Increase intensity of vehicle tail light corona
 - MTA: Disable setting the occupied's vehicles health to 75.0f when a burning ped enters it
 - MTA: Thrown projectiles throw more accurately
 
<details>
 <summary><strong>Since v1.1</strong></summary>

 - Fixed emergency vehicles (FixStreamingDistScale)
 - Moved save pickup in Madd Dogg's Mansion
 - Moved a bribe to the broken bridge from SF building
 - Moved a rifle pickup outside of the SF Stadium wall
 - Fixed cutscene FOV (disabled by default, incomplete, black borders are better?)
 - Fixed sky multitude (a glitch on high speeds)
 - Fix rear lamps using the wrong damage state, including vehicles with a single tail light, `FixCarsBacklightLightState`
 - Sand/Dust particles from bullets are limited because they are creating a lot of lag
 - Fixed red marker cannot be placed on the right side of the screen
</details>
 
<details>
 <summary><strong>Since v1.0</strong></summary>

 - Animated textures (UVAnim)
 - Vertex Weights
 - Swimming speed
 - CJ magnetting to stealable objects only when very close
 - Madd Dogg's Basketball glitch fixed by replacing save file
 - CJ can leave any vehicle at high speeds
 - CJ no more can drop JetPack while he's in air
 - Weapon penalty clean-up when CJ dies
</details>

### Optimised CPU math

These options default to `1` in supported games. Set an option to `0` under `[OptimiseCPUMath]` to disable it.
They are used to optimise CPU usage. This results in a better performance **or** better battery usage.
 - `OptimizeMatrixMultiplyNEON` speeds up RenderWare matrix multiplication during bone hierarchy updates and skin matrix preparation.
 - `OptimizeSkinMatrixPackingNEON` packs bone matrices on the CPU before they are uploaded for GPU skinning.
 - `OptimizeAnimKeyFrameApplyNEON` converts animation keyframes into local bone matrices using NEON.
 - `OptimizeSphereCullingNEON` batches four camera frustum planes when an object passes the first two visibility checks.
 - `OptimizeQuaternionBlendNEON` blends all four quaternion components at once during skeletal animation updates.
 - `OptimizeAnimDecompressionNEON` expands compressed keyframes as they enter the animation cache. Available in San Andreas 2.00/2.10.
 - `OptimizeWaterMaskNEON` rebuilds the visible water mask mesh in vertex batches during rendering. Available in Vice City 1.09/1.12.
 - `OptimizeWaterWavesNEON` calculates wave height, normals and lighting for high-detail water vertices. Available in San Andreas 2.00/2.10 (when SkyGFX Mobile is absent).
 - `OptimizeLineBoxNEON` speeds up line-of-sight and sphere-cast checks against collision boxes. Available in San Andreas 2.00/2.10.
