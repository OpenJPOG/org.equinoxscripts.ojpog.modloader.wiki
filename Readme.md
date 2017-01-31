Here you go.  On the first run you'll have to "install" JPOG: basically run the jar, click "Import Mod", navigate to your JPOG install folder -- the one with SimJP.exe -- and click open.  This will be installed into `%AppData%\OpenJPOG Modloader\mods` as a mod.  Then you need to select the "Jurassic Park: Operation Genesis" mod and install it.  At this point you're ready to launch an unmodded JPOG; to mod it you have to add more mods into the mods folder.
To package a mod for use with this tool, create a folder in the mods folder (see above).  Name this folder anything you want -- it doesn't matter right now -- but you should probably use the name of your mod.  Then open this folder, (`%AppData%\OpenJPOG Modloader\mods\yourmod`), and put any files you want installed in it just like you would the normal JPOG folder.  For example, if I was installing models I might copy `Galli.tmd` to `mods\yourmod\Data\Models\Galli.tmd`.
If I'm installing a texture/skin I have two options:
- I can copy a material library in: `dinos_flamingcliffs.tml` -> `mods\yourmod\Data\matlibs\dinos_flamingcliffs.tml`
- I can copy two textures, `Galli_live.png` and `Galli_dead.png` into `mods\yourmod\Data\matlibs\dinos_flamingcliffs_tml\Galli_0.png` (And `Galli_1.png` for the dead texture)
You then need to create a manifest for you mod.  Essentially you just create a file, `mods\yourmod\manifest.json` with the following contents:
```
{"name":"My Awesome Mod","author":"ProModder2016","url":"http://amazing_mods.com","version":{"major":13,"minor":3,"patch":7}}
```