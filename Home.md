# For Players

All content is documented in-game through the **HNI Guidebook** item.

# For Modpack Creators

## Generated Recipes

By default, recipes are automatically generated based on the registered Data Models. By editing the config (located @ `.minecraft/config/hostile_neural_industrialization-startup.toml`) you can:

- Modify amount of items required on input and output;
- Modify duration;
- Modify energy used;
- Make recipes require and/or output a fluid that varies depending on the mob's origin dimension.


If these are insufficient for your needs, you'll need to disable generated recipes and manually create your own using our Ingredients.

## Ingredients

HNI provides custom ingredients so that you can either make all of your recipes manually or more easily use Hostile Neural Networks content in custom recipes. Yay for mod integration :D

### Data Model Ingredient

```
{
  "type": "hostile_neural_industrialization:data_model",
  "model": "hostilenetworks:blaze",
  "tier": "hostilenetworks:superior",
  "allow_higher_tiers": true, # optional - in this case, models on both superior and self aware tiers will be allowed
  "probability": 0.0 # default MI stuff - include on machine recipes so your model isn't consumed
}
```

<details>
  <summary>Example recipe</summary>
  
```js
event.recipes.hostile_neural_industrialization.electric_simulation_chamber(1, 100)
  .itemIn({
    "type": "hostile_neural_industrialization:data_model",
    "model": "hostilenetworks:creeper",
    "tier": "hostilenetworks:basic",
    "allow_higher_tiers": true,
    "probability": 0.0
  })
  .itemOut("1x minecraft:gunpowder")
```

```
{
  "type": "hostile_neural_industrialization:electric_simulation_chamber",
  "duration": 100,
  "eu": 1,
  "item_inputs": [
    {
      "type": "hostile_neural_industrialization:data_model",
      "model": "hostilenetworks:creeper",
      "tier": "hostilenetworks:basic",
      "allow_higher_tiers": true,
      "probability": 0.0
    }
  ],
  "item_outputs": [
    {
      "amount": 1,
      "item": "minecraft:gunpowder"
    }
  ]
}
```
  
</details>

Note that data increases are particular to HNI's Simulation Chambers and won't happen with any other recipe types!

### Prediction Ingredient

```
{
  "type": "hostile_neural_industrialization:prediction",
  "model": "hostilenetworks:blaze"
}
```

<details>
  <summary>Example recipe</summary>

```js
event.recipes.hostile_neural_industrialization.large_loot_fabricator(1, 100)
  .itemIn({
    "type": "hostile_neural_industrialization:prediction",
    "model": "hostilenetworks:pig"
  })
  .itemOut("1x minecraft:beacon")
```
  
```
{
  "type": "hostile_neural_industrialization:large_loot_fabricator",
  "duration": 100,
  "eu": 1,
  "item_inputs": [
    {
      "type": "hostile_neural_industrialization:prediction",
      "model": "hostilenetworks:pig"
    }
  ],
  "item_outputs": [
    {
      "amount": 1,
      "item": "minecraft:beacon"
    }
  ]
}
```
  
</details>

## Mono Loot Fabricator's particularity

This specific machine is a little quirky due to the fact that all recipes use a process condition to specify that a loot must be selected beforehand (requires MI v2.3.11 and above):

```js
event.recipes.hostile_neural_industrialization.mono_loot_fabricator(128, 100)
  .itemIn({
    "type": "hostile_neural_industrialization:prediction",
    "model": "hostilenetworks:creeper"
  })
  .itemOut("64x minecraft:gunpowder")
  .fluidIn("1000x modern_industrialization:oxygen")
  .fluidOut("5000x modern_industrialization:creosote")
  .registeredCondition({
    "hostile_neural_industrialization:loot_id": {
      "loot_id": "minecraft:gunpowder"
    }
  })  
```

**Do not add a recipe without this condition** - due to the way MI works, it'll always take preference over all other recipes with the same item that have the condition.
