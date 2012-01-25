##Multiverse Inventories Sample Config

If first_run is left as true, Multiverse-Inventories will generate a single default group sharing everything between all known worlds at startup.

```
# ===[ Multiverse Inventories Config ]===
settings:
  # This is the locale you wish to use.
  locale: en
  # Setting this to true enables debug mode.
  debug_mode: false
  # If this is true it will generate world groups for you based on MV worlds.
  first_run: false
# This is where you configure your world groups
# example below: 
#    groups:
#      example_group:
#        worlds:
#        - world1
#        - world2
#        shares:
#        - all
# In this example, world1 and world2 will share everything sharable.
# When things are shared this means they are the SAME for each world listed in the group.
# Options for shares: inventory, exp, health, hunger, beds
# Worlds not listed in a group will have a separate personal inventory/stats/bed.
groups:
  default:
    worlds:
    - world
    - world_nether
    - world_the_end
    shares:
    - '*'
```