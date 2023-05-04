### Abilities

```javascript
CONFIG.EverydayHeroes.abilities.hon = {
  label: "Honor",
  abbreviation: "hon",
};
```

```javascript
CONFIG.EverydayHeroes.defaultAbilities.defense = "dex"; // Defense calculation if none is provided by archetype
CONFIG.EverydayHeroes.defaultAbilities.hitPoints = "con"; // Ability added to hit points at each level
CONFIG.EverydayHeroes.defaultAbilities.melee = "str"; // Used for melee attacks
CONFIG.EverydayHeroes.defaultAbilities.initiative = "dex"; // Initiative calculations
CONFIG.EverydayHeroes.defaultAbilities.ranged = "dex"; // Used for ranged attacks
```

### Ammunition Types

```javascript
CONFIG.EverydayHeroes.ammunitionTypes.plasma = {
  label: "Plasma"
};
```

### Creature Types

```javascript
CONFIG.EverydayHeroes.creatureTypes.animal.subtypes.mutated = "Mutated Creature";
CONFIG.EverydayHeroes.creatureTypes.god = {
  label: "God",
  subtypes: {
    good: "Good",
    evil: "Evil",
    neutral: "Neutral"
  }
};
```

### Damage Types

```javascript
CONFIG.EverydayHeroes.damageTypes.laser = {
  label: "Laser"
};
```

### Equipment Properties

```javascript
CONFIG.EverydayHeroes.equipmentProperties.backfire = {
  label: "Backfire"
};
CONFIG.EverydayHeroes.applicableProperties.weapon.push("backfire");
```

### Max Level

```javascript
CONFIG.EverydayHeroes.maxLevel = 20;
```

### Movement Type

```javascript
CONFIG.EverydayHeroes.movementTypes.teleport = "Teleport";
```

### Roles

```javascript
CONFIG.EverydayHeroes.roles.defender = "Defender";
```

### Senses

```javascript
CONFIG.EverydayHeroes.senses.echolocation = "Echolocation";
```

### Skills

```javascript
CONFIG.EverydayHeroes.skills.zero = {
  label: "Zero-G",
  ability: "dex"
};
```

