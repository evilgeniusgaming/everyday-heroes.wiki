Everyday Heroes supports custom skill, but adding them requires a bit of simple Javascript in a world or module script. First create a new Javascript file like the example here and place it within your world (if you are adding to a specific world) or module (if you have a shared module) folder:

**skills.js**
```javascript
Hooks.on("init", () => {
  CONFIG.EverydayHeroes.skills.mysk = { // Replace `mysk` with what whatever you want for the skill path (e.g. `@skills.mysk.mod`)
    label: "My New Skill",              // Name of your skill
    ability: "con"                      // ID of the default ability this skill uses
  };
});
```

Next, open up your `world.json` or `module.json` file within your world folder and add a `"esmodules"` line at the end that links to your newly created file:

**world.json**
```jsonc
{
  "title": "World",
  "id": "world",
  "system": "everyday-heroes",
  "coreVersion": "10.291",
  "compatibility": {
    "minimum": "10",
    "verified": "10"
  },
  "systemVersion": "0.1.3",  // Don't forget to add a comma here so you don't get a JSON error
  "esmodules": ["skills.js"] // The file name here should match whatever you named your javascript file
}
```

Restart Foundry to reload the world or module manifest and everything should be good to go.

Other configuration options can be changed the same way. Check [[Configuration Customization]] for a more extensive list.