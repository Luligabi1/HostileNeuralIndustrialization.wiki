# For Players

All content is documented in-game through the **HNI Guidebook** item.

# For Modpack Creators

## Generated Recipes

By default, recipes are automatically generated based on the registered Data Models. By editing the config (located @ `.minecraft/config/hostile_neural_industrialization-startup.toml`) you can:

- Modify amount of items required on input and output;
- Modify duration;
- Modify energy used;
- Make recipes require and/or output a fluid.


If these are insufficient for your needs, you'll need to disable generated recipes and manually create your own using our Custom Ingredients.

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
  
```
{
  "type": "hostile_neural_industrialization:large_loot_fabricator",
  "duration": 100,
  "eu": 1,
  "item_inputs": [
    {
      "type": "hostile_neural_industrialization:prediction",
      "model": "hostilenetworks:pig",
      "amount": 64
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