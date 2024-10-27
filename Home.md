# BetterBundle Classic

---

### Plugin dependencies
- Vault [Required]
- PlaceHolderAPI (Optional)

---

### Main function

- Bundle Storage

  - The bundle can be opened by right head or left hand.
  - The bundle content is encrypted using Base64 encoding
  - Base64 encoding is encrypted and compressed using the Lz4 compression algorithm
  - When others open the same bundle, it will display as occupied
  - Bundle has sort inventory function (Shift + Right-click (Empty Slot))
  - Using CustomTagContainer to storage ID (1.13+)
  - Detect Lore (1.12)

- Bundle manage [PREMIUM]

  - Bundle has manage menu to manage skill and upgrade
  - Can check the bundle skill status or level

- Bundle upgrade

  - The upgradable buundle can expand its internal capacity up to the customized maximum capacity
  - There are two modes to choose from for the required upgrade points

- Bundle talent [PREMIUM]

  - Each bundle has different usage skill access
  - Bundle has 6 skills: Fishing storage, Mineral storage, Crops storage, MobDrops storage, Death keep, Chunk storage
  - Customizable points required for each skill under different permission groups
  - Talent can be enabled/disabled through configuration file settings
  - The display names of stored items will be consistent with the client language

- Bundle blueprint [PREMIUM]

  - Support setting various blueprints, which will be stored in the same normal bundle
  - Items can be pre placed in the inventory. The items will follow the bundle obtained by the player when blueprint given.
  - Random skills can be given and whether they do not require purchase can be set

- Bundle check (OP)

  - Support viewing the contents of bundle with different IDs and making changes
  - Support offlinePlayers check

- Player query (OP)

  - Support viewing storage bags held by players/offline players
  - Support viewing various statuses and details of storage bags

- MySQL support

  - Support cross server synchronization of warehouse data and player points
