# Installation Instructions (v1.11.3)

1. Ensure you have NullpoMino v7.5.0 installed. **Building NullpoMino from the bleeding edge source code will not work!**
2. Download a ModePile `.zip` or `.tar.gz` from the latest [Releases](https://github.com/MF42-DZH/ModePile/releases). Make sure to get one of the `ModePile-` files and not `Source Code`.
3. Locate your NullpoMino installation folder.
4. If you see a `bin` folder, continue to Step 5.
5. If you don't see the `bin` folder mentioned in Step 3, create it, then open `NullpoMino.jar` with an archival program such as `7Zip`, `PeaZip`, etc., and extract every folder from the JAR into the `bin` folder you've just created.
6. Extract your installed ModePile archive.
7. Copy the `bin`, `config` and `res` directories from the extracted ModePile archive into your NullpoMino directory. If your system asks to perform a folder or directory merge, do so.
8. Add the following to `[NullpoMino]/config/list/mode.lst`. (**After this step, you are done if you just want the mod installed. If you want full functionality / QoL, continue further with Step 9 and beyond.**):

```
bin.sylveon.nullpomino.mods.SubscriberChallenge
mandl.nullpo.custom.modes.RetroMania2Mode
zeroxfc.nullpo.custom.modes.IdiotMode
zeroxfc.nullpo.custom.modes.Accelerator
zeroxfc.nullpo.custom.modes.FireworkChallenge
zeroxfc.nullpo.custom.modes.Scanline
zeroxfc.nullpo.custom.modes.ColourPower
zeroxfc.nullpo.custom.modes.ScoreTrial
zeroxfc.nullpo.custom.modes.Joker
zeroxfc.nullpo.custom.modes.MissionMode
zeroxfc.nullpo.custom.modes.Minesweeper
zeroxfc.nullpo.custom.modes.Collapse
zeroxfc.nullpo.custom.modes.TwoThousandAndFortyEight
zeroxfc.nullpo.custom.modes.ExpressShipping
zeroxfc.nullpo.custom.modes.SingleDeathMarathon
zeroxfc.nullpo.custom.modes.EXReborn
zeroxfc.nullpo.custom.modes.Pong
zeroxfc.nullpo.custom.modes.MarathonTwo
zeroxfc.nullpo.custom.modes.ShadowMarathon
zeroxfc.nullpo.custom.modes.Constantris
zeroxfc.nullpo.custom.modes.RollTraining
zeroxfc.nullpo.custom.modes.Deltatris
```

9. Add the following to `[NullpoMino]/config/list/modefolder.lst`:

```
:0XFC'S MODES
2048
ACCELERATOR
COLLAPSE
COLOUR POWER
CONSTANTRIS
DELTATRIS
EXPRESS SHIPPING
EX REBORN
FIREWORK CHALLENGE
GEM SWAP
IDIOT% MODE
JOKER
MARATHON II
MINESWEEPER
MISSION MODE
PONG
ROLL TRAINING
SCANLINE
SCORE TRIAL
SHADOW MARATHON
SINGLE DEATH MARATHON

:MANDL27'S MODES
RETRO MANIA 2

:RY00001'S MODES
SUBSCRIBER CHALLENGE
```

10. Add the following to `[NullpoMino]/config/list/recommended_rules.lst`:

```
:IDIOT% MODE
config/rule/StandardHard.rul
config/rule/StandardHard128.rul
config/rule/SRSRS.rul
config/rule/Classic3.rul
config/rule/ClassicEasyB2.rul

:ACCELERATOR
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:SCANLINE
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:COLOUR POWER
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:FIREWORK CHALLENGE
config/rule/StandardHard.rul
config/rule/StandardHard128.rul
config/rule/SRSRS.rul
config/rule/ClassicLenient.rul
config/rule/Classic3.rul
config/rule/ClassicEasyB2.rul

:SCORE TRIAL
config/rule/StandardHard.rul
config/rule/StandardHard128.rul
config/rule/SRSRS.rul
config/rule/ClassicLenient.rul
config/rule/Classic3.rul
config/rule/ClassicEasyB2.rul
config/rule/DTET.rul

:JOKER
config/rule/StandardHard.rul
config/rule/StandardHard128.rul
config/rule/SRSRS.rul
config/rule/ClassicLenient.rul
config/rule/Classic3.rul
config/rule/ClassicEasyB2.rul
config/rule/DTET.rul

:MISSION MODE
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:SINGLE DEATH MARATHON
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:EX REBORN
config/rule/T-EXClassic.rul
config/rule/T-EXModern.rul

:MARATHON II
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:SHADOW MARATHON
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:RETRO MANIA 2
config/rule/Classic0.rul
config/rule/Classic068K.rul
config/rule/ClassicS.rul
config/rule/LTris.rul

:SUBSCRIBER CHALLENGE
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:CONSTANTRIS
config/rule/Standard.rul
config/rule/SRSRS.rul
config/rule/StandardFastB.rul
config/rule/StandardFriends.rul
config/rule/StandardJ.rul

:ROLL TRAINING
config/rule/Classic2.rul
config/rule/Classic3.rul
config/rule/StandardHard.rul

:DELTATRIS
config/rule/Standard.rul
config/rule/StandardHard.rul
config/rule/Classic3.rul
config/rule/SRSRS.rul
```

11. Add the following to `[NullpoMino]/config/lang/modedesc_default.properties`:

```
IDIOT%_MODE=Spin TGM?
ACCELERATOR=Marathon, but play fast!
LINE_CHALLENGE=Tetris Dekaris' line challenge.
FIREWORK_CHALLENGE=Launch fireworks!
SCANLINE=Wait for the scanner to clear lines out!
COLOUR_POWER=Clear lines with pieces of certain colours to get powerups!
SCORE_TRIAL=DTET-inspired timed score mode.
JOKER=Be careful of your line clears.
MISSION_MODE=Clear Puyo Puyo-styled missions!
MINESWEEPER=Wait a second, this isn't Tetris. This is Minesweeper!
COLLAPSE=Get ready to click squares! (Requires mouse if not on Swing instance.)
2048=The classic game of exponential growth in tile value.
EXPRESS_SHIPPING=Fill the fields! With a mouse! (Incompatible with Swing Instance.)
SINGLE_DEATH_MARATHON=Yo, I heard you like big pieces!
EX_REBORN=A remastering of a unique clone.
PONG=As basic and to-the-point as it gets. Keyboard-controlled.
MARATHON_II="If Marathon was so good..." (WARNING: Has quick flashing colours.)
SHADOW_MARATHON=Marathon, but your pieces are DIY.
RETRO_MANIA_2=Sega ***ris '99!
SUBSCRIBER_CHALLENGE=git gud, get subscriber!
CONSTANTRIS=Hope you can maintain speed.
ROLL_TRAINING=Practice your credit roll plays here.
DELTATRIS=How fast can you stack?
Folder_RY00001'S_MODES=ry00001's custom modes. WIP.
Folder_0XFC'S_MODES=0xFC963F18DC21's custom modes. WIP.
Folder_MANDL27'S_MODES=MandL27's custom modes. WIP.
```

12. Add the following to `[NullpoMino]/config/list/wallkick.lst`:

```
zeroxfc.nullpo.custom.wallkick.TexmasterWorldWallkick
zeroxfc.nullpo.custom.wallkick.StandardMirroredWallkick
zeroxfc.nullpo.custom.wallkick.SuperDTETWallkick
zeroxfc.nullpo.custom.wallkick.ClassicLenientWallkick
zeroxfc.nullpo.custom.wallkick.SomeRandomShittyRotationSystemWallkick
zeroxfc.nullpo.custom.wallkick.TetrisEXWallkick
zeroxfc.nullpo.custom.wallkick.FallingDownWallkick
```

13. Add the following to `[NullpoMino]/config/list/randomizer.lst`:

```
zeroxfc.nullpo.custom.random.DroughtedPieceBiasRandomizer
zeroxfc.nullpo.custom.random.TerrorInstinctRandomizer
```

## Notes

- For controls and other notes, please consult the `POST_BUILD_INSTALLATION_vXXXXX.txt` file where you extracted the ModePile archive.
- These files were built on Java 8. NullpoMino was also built primarily for Java 8. There is no guarantee either will work with other Java versions (Java 8 is also known as Java 1.8, confusingly).