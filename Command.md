
# Prefix

- /betterbundle OR /bbundle

---

# Basic command

- upgrade | Open upgrade menu (Bundle in MainHand)

# OP/Console command

- get [<1>] [<2>] [<3>] [<4>] || Give player a bundle

   - <1> Bundle type: `Mini`(9 sizes) `Tiny`(18 sizes) `Medium`(27 sizes) `Large`(36 sizes) `Huge`(45 sizes) `Massive`(54 sizes <Unupgradable>)
   - <2> `true/false` | If type is `Massive` , cannot be true
   - <3> Fill in a value that must be greater than the base number and can only be a multiple of 9
   - <4> Player name


- give [<1>] [<2>] [<3>] || Give player a bundle with ID or amount of coin

   - <1> Type: `bundle` `coin`
   - <2> Player name
   - <3> Integer value

- check [ID] || Query bundle contents with the corresponding ID (✘Console)

- info [Player name] || Query the information and details of the bundle held by the player

- reload || Reload plugin