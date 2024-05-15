Dumping ground for various quirks in mods I've found while developing this pack. Recording both for my own reference and for other packdevs. Applicable to 1.20.1 Forge unless otherwise specified

# Twilight Forest & Datapacks

* The ingame build height in the Twilight Forest is the height value of Twilight Forest's dimension type (`dimension_type\twilight_forest_type.json`) **minus 32.**
* Twilight Forest defines some aspects of generation using a custom `wrapped_generator` object inside `dimension\twilight_forest.json`. The core aspect is the array of objects in `biome_landscape`; each object defines biome information as follows:
* * `biome_layers`: Layering of each biome;
* * `depth`: Base height of each biome surface;
* * `key_biome`: Surface biome of the biome;
* * `scale`: Height variation of the biome.