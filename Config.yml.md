##Multiverse Inventories Sample Config

If first_run is left as true, Multiverse-Inventories will generate a single default group sharing everything between all known worlds at startup.

```
# ===[ Multiverse Inventories Config ]===
settings:
  # This is the locale you wish to use.
  locale: en
  debug_mode:
    # Enables debug mode.
    enable: false
  # If this is true it will generate world groups for you based on MV worlds.
  first_run: true
  # If this is true it will allow people with sufficient permissions
  # to bypass world groups and/or worlds set here in config.
  use_bypass_permissions: false
# This is where you configure your world groups

# example below:
# groups:
#   survival_group_1:
#     worlds:
#     - world
#     - world_nether
#     - world_the_end
#     shares:
#     - all
#   survival_group_2:
#     worlds:
#     - world2
#     - world2_nether
#     - world2_the_end
#     shares:
#     - all
```