# Tinkerer
### Description:
The Tinkerer is a recycling tool to get back some kind of reward instead of just throwing it into the lava. If you have old enchanted armor, tools, weapons, or enchantment books in your storage that you don't use or don't want you can recycle them to get XP or mystery dust for them.

### Example:
1. Run the command `/Tinkerer` `/Tinker`
2. Click the items you want to recycle
3. Look at the rewards you get on the right side
4. Click any items you want to take back
5. Click the recycle button to receive your rewards.

# Black Smith
### Description:
The Black Smith is used to combine the custom enchantments from items. It acts just like the normal anvil but instead for custom enchantments. Each new enchantment on the item and enchantment upgrades that go onto the item will cost more and more XP.

### Example:
1. Run the command `/BlackSmith` `/BS`
2. Click the two items you wish to combine
3. Check out how much the new item will cost
4. Click on the new item to finalize the deal

# GKitz
### Description:
The GKitz act like normal kits but can have random enchantment levels on the items. This is good for daily or weekly kits so that the player gets armor that can be fully upgraded or will have random leveled enchantments on the items.

### Example:
https://github.com/badbones69/Crazy-Enchantments/blob/v1.8/plugin/src/main/resources/GKitz1.13-Up.yml#L42-L65

# Lost Books
### Description:
The lost books are great for giving a player as a reward because it is an unknown enchantment book. This means the book doesn't know its enchantment until right-clicked. When right-clicked it will reveal the enchantment that the book is.

# Rates
### Success Rate Description:
Success rates will determine if the enchantment book is added to the item. The higher the rate the better chance you have of it being added to the item. If the success rate succeeded then the enchantment will be added even if the destroy rate happens to try and break the item.
### Destroy Rate Description:
Destroy rate will break the item and book that is used in the event. If it is successful and the success rate fails then the book and item will both be destroyed unless the item that is being enchanted has a white scroll on it then only the book will break.
### No Rate Description:
If neither the Success or Destroy rate is successful then the enchantment book fails and only the book is destroyed.

# Dust
### Mystery Dust Description:
Mystery Dust when a right-click has a 1/3 chance of being either Success Dust, Destroy Dust, or Failed Dust.
### Success Dust Description:
Success Dust, when dropped onto a custom enchantment book, will make the success rate on the book rise by whatever the % on the book tells you.
### Destroy Dust Description:
Destroy Dust when dropped onto a custom enchantment book will make the destroy rate on the book drop by whatever the % on the book tells you.
### Failed Dust Description:
Failed dust is useless unless you need the gun powder for TnT or Fireworks. Fireworks is a good thing to use this to make sweet fireworks to put on a show with. (By default it is gun powder and it can be changed in the config)

# Scrolls
### White Scroll Description:
White Scrolls allow the item they are put on to not be broken by the custom enchantments Destroy Rate.
### Black Scroll Description:
Black Scrolls, when put onto an item with custom enchantments, will take a random enchantment off the item and return it to the user as an enchantment book.

# Protection Crystal
### Description:
Protection Crystals are used to protect items from being dropped on death. They can be placed on any item and will add lore to the bottom of the item saying it's protected.

# The Scrambler
### Description:
The Scrambler is a way for a player to re-roll the success and destroy rates on their book. This allows a bad enchantment book to be re-rolled to try and get a better enchantment book.

# Enchantment Limiter
### Description:
The enchantment limiter is meant to make it so players can't set an infinite amount of enchantments onto and item but instead limit the amount they can put on. This is done through permissions to allow different ranks to put different amounts of enchantments onto an item. This does not stop players with lower permissions to use an item with more enchantments then they can put on the item though.