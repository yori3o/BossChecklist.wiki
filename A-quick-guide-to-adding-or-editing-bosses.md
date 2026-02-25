1. Download a [template](https://github.com/yori3o/BossChecklist/blob/1.21.1/addon-example.jar) that adds a pig as a boss by default.

2. Open the file as an archive.

3. Find bosses.json in the assets section.
- If you want to add a new boss, specify all the desired fields according to the [structure](https://github.com/yori3o/BossChecklist/wiki/1.1-Client-list-Json-structure), replacing pig.
- If you want to edit an existing one, specify the desired id and the "replace" field, which indicates whether your fields will be merged or replaced with the old ones.

4. Adjust the scale and y_offset so the boss is in its proper place and doesn't extend beyond the GUI. Unfortunately, this can't be done automatically. If it's broken, enable "broken_model" and place a square png in textures/bosses with the same name as the boss ID, but replacing the ":" with "_".

5. Find en_us.json and add the boss's name, mod name, and spawn info, replacing the pig. You can also add any other translation.

6. Find server_bosses_ids.json in the data section.
- If you're adding a new boss, simply replace the pig ID with yours.
- If you're not adding new bosses, remove the pig, leaving the file empty [], or delete it along with the folder.

7. Fill in the metadata: fabric.mod.json, neoforge.mods.toml, etc., making sure to come up with your own addon ID, name, etc.

8. Make sure you've removed the pig. Also, check that the JSON file syntax is correct, otherwise everything will break.

If you have any other questions, don't hesitate to ask in Issues or elsewhere.
Also, if you're a boss mod developer, you can add the addon's contents to your mod for native compatibility.