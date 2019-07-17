There's a tool for creating weapon attacks called `AttackCreator`.

To run it you will have to launch the `dev_tools/AttackCreator.tscn` scene, or press `PAGE_DOWN` button in the `MainMenu` scene.

You are then greeted by a screen, where you can change all kinds of attack stats to get the attack you want.

When you are finished, you can save the attack by clicking "Save attack pattern", and entering the attack name.

After doing that, a file named `<your entered attack name>.json` will appear. To add that attack to the game, open `data/items.json`, find/add the item you want to have that attack, and copy paste the contents from the `json` file there.