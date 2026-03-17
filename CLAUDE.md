ClassicUO instance properties:
'CLIENT own: playerGetSerial, getPing, testObjFunction, castSpell, castSpellTo, say, sysMsg, headMsg, useSkill, useVirtue, equipItem, attack, fly, land, useObject, clickObject, useType, openPaperdoll, findObject, findType, findAllOfType, findAllItemsOfType, findAllMobilesOfType, findItemOnLayer, ignoreObject, removeFromIgnoreList, clearIgnoreList, isInIgnoreList, getIgnoreList, setIgnoreList, moveItem, moveItemOnGroundOffset, moveType, moveTypeOnGroundOffset, pickUp, dropItem, heldItem, waitForHeldItem, waitForHeldItemIsEmpty, target, targetType, targetGround, targetTile, targetTileOffset, targetTileRelative, clearTargetQueue, waitForTargetOpen, waitForItemInContainer, waitForTargetEntity, waitForTargetSelf, waitTargetType, isWaitingForTarget, cancelTarget, isTargeting, selectEntity, getLastEnemySerial, getLastTargetSerial, getLastObjectSerial, getLastCombatantSerial, setAbility, walk, run, setSkillLock, journalContainsText, journalWaitForText, journalClear, gumpReply, gumpClose, gumpExists, gumpContainsText, gumpFindWithText, gumpHasButton, gumpSwitchPage, gumpSetCheckbox, gumpSetTextEntry, promptExists, waitForPrompt, promptSendResponse, getClientFeatures, menuPopupExists, menuPopupGetContent, menuPopupClose, waitForMenuPopup, waitForMenuPopupContent, menuPopupRequest, menuPopupSendSelection, horizontalMenuSelect, getMobiles, getItems, getSkill, getSkills, queryClientTarget, itemGetContainer, itemIsContainer, itemGetAmount, itemGetLayer, itemGetContents, entityGetGraphic, entityGetX, entityGetY, entityGetZ, entityGetName, entityGetFlags, entityGetHue, entityGetHits, entityGetMaxHits, entityGetDirection, entityIsHidden, entityGetDistance, entityGetDistanceFromPlayer, mobileGetStamina, mobileGetMaxStamina, mobileGetMana, mobileGetMaxMana, mobileIsPoisoned, mobileIsYellowHits, mobileIsFemale, mobileGetNotoriety, mobileInWarMode, mobileIsParalyzed, mobileIsDead, playerGetColdRes, playerGetDamageIncrease, playerGetDamageMax, playerGetDamageMin, playerGetDefenseChanceIncrease, playerGetDexerity, playerGetEnergyRes, playerGetFasterCasting, playerGetFasterCastRecovery, playerGetFireRes, playerGetFollowers, playerGetMaxFollowers, playerGetGold, playerGetHitChanceIncrease, playerGetIntelligence, playerGetLowerManaCost, playerGetLowerReagentCost, playerGetLuck, playerGetMaxColdResistence, playerGetMaxDefenseChanceIncrease, playerGetMaxEnergyResistence, playerGetMaxFireResistence, playerGetMaxPhysicResistence, playerGetMaxPoisonResistence, playerGetPhysicalRes, playerGetPoisonRes, playerGetSpellDamageIncrease, playerGetStatsCap, playerGetStrength, playerGetSwingSpeedIncrease, playerGetTithingPoints, playerGetWeight, playerGetMaxWeight, playerGetHunger, playerGetShortTermMurders, playerGetLongTermMurders, playerGetHealBonus, playerGetMagicImmunity, playerGetMagicReflect, playerGetPhysicalProtection, playerGetPoisonProtection, playerGetFireProtection, playerGetWaterProtection, playerGetAirProtection, playerGetEarthProtection, playerGetNecroProtection, playerGetAbilityPrimary, playerGetAbilitySecondary, playerDressKr, playerUndressKr, playerIsBuffDebuffExists, playerWaitForBuffDebuff, processMacro, allNames, quitGame, toggleAlwaysRun, closeAllGumps, closeCorpses, closeAllHealthBars, closeInactiveHealthBars, zoomReset, zoomIn, zoomOut, toggleChatVisibility, setGrabBag, toggleNameOverheads, toggleAuras, getStatic, getTile, getTerrainList, isTextboxFocused, getEntityOrControlAtCursor, getLastGumpServerSerial, waitForGump, sendBuyRequest, sendSellRequest, queryItemOPL, queryItemSingleClickName, queryItemOplOrSingleClickData, getLastVendorEvent, waitForVendorGump, setChatIgnoreList, setSoundFilters, getWorldMapIndex, worldMapGetMarkers, worldMapAddMarker, worldMapRemoveMarker, worldMapGoTo, worldMapOpen, worldMapClose, worldMapParseSextant, worldMapRemoveAllMarkers, worldMapWriteIconFile, worldMapImportMarkers'
'Mobile type: function'
'Mobile keys: length, name, prototype'
'Mobile proto: constructor, stamina, maxStamina, mana, maxMana, isPoisoned, isYellowHits, isFemale, notoriety, inWarMode, isParalyzed, isDead, equippedItems'
'Entity type: function'
'Entity keys: length, name, prototype'
'GameObject type: function'
'GameObject keys: length, name, prototype, serialize, is, serialFrom'
'Item type: function'
'Item keys: length, name, prototype'
'Gump proto: constructor, exists, reply, close, containsText, hasButton, switchPage, setCheckbox, setTextEntry, horizontalMenuSelect'


ClassicUO Deep inspect client prototypes:
'CLIENT proto: constructor, toString, toLocaleString, valueOf, hasOwnProperty, isPrototypeOf, propertyIsEnumerable, proto, defineGetter, defineSetter, lookupGetter, lookupSetter'
'PLAYER proto: constructor, map, say, cast, castTo, useSkill, useVirtue, equip, attack, fly, land, toggleFlying, useItemInHand, useLastObject, openDoor, bow, salute, toggleWarMode, use, click, useType, moveItem, moveItemOnGroundOffset, moveType, moveTypeOnGroundOffset, setAbility, walk, run, setSkillLock, getSkill, getAllSkills, serial, coldResistance, damageIncrease, damageMax, damageMin, defenseChanceIncrease, dexterity, energyResistance, fasterCasting, fasterCastRecovery, fireResistance, followers, maxFollowers, gold, hitChanceIncrease, intelligence, lowerManaCost, lowerReagentCost, luck, maxColdResistence, maxDefenseChanceIncrease, maxEnergyResistence, maxFireResistence, maxPhysicResistence, maxPoisonResistence, physicalResistance, poisonResistance, spellDamageIncrease, statsCap, strength, swingSpeedIncrease, tithingPoints, weight, weightMax, primaryAbility, secondaryAbility, hasBuffDebuff, waitForBuffDebuff, backpack, dressKr, undressKr'
'TARGET proto: constructor, entity, self, terrain, terrainWithOffset, terrainRelativeToEntity, open, lastSerial, last, lastObjectSerial, lastObject, query, wait, waitTargetEntity, waitTargetSelf, waitTargetType, clearQueue, cancel, repeatLast'
'POPUP proto: constructor, reply, request, exists, waitUntilOpen, waitForContent, close, content'
'JOURNAL proto: constructor, containsText, waitForText, waitForTextEvery, waitForTextAny, clear'
'IGNORELIST proto: constructor, add, remove, contains, values, replace, clear'
'GUMP type: function'
'GUMP keys: length, name, prototype, exists, lastSerial, last, findOrWait, closeAll, lastVendorBuyData, lastVendorSellData, waitForVendorGumpData'


claude.md — ClassicUO Web Client Scripting Reference
Last updated: March 15, 2026
Learned through trial and error while building an Animal Taming script.
API discovery is ongoing. Methods are not enumerable so must be probed by name.


=====================================================
GLOBAL OBJECTS AND CLASSES
=====================================================

Singleton objects (lowercase, ready to use):
  client     - Main API for interacting with the game world
  player     - The player character
  journal    - System journal / message log
  target     - Target cursor helper (not fully explored yet)

Classes (uppercase, constructors/static methods):
  Gump       - Gump (UI dialog) helper with static methods
  Target     - Target class (not fully explored yet)
  Item       - Item class (not fully explored yet)
  Mobile     - Mobile class (not fully explored yet)
  Entity     - Entity class (not fully explored yet)
  Journal    - Journal class (not fully explored yet)

Utility functions:
  log("message")    - Print to script console
  sleep(ms)         - Pause execution in milliseconds


=====================================================
CLIENT — CONFIRMED METHODS
=====================================================

Mobiles and Entities:
  client.getMobiles()                         - Returns array of mobiles (can be numbers or objects with .serial)
  client.mobileGetNotoriety(serial)           - Returns notoriety integer
  client.entityGetDistanceFromPlayer(serial)  - Returns float distance
  client.entityGetName(serial)                - Returns string name

Combat:
  client.attack(serial)                       - Attack a mobile

Targeting:
  client.waitForTargetOpen(timeoutMs)         - Wait for target cursor to appear
  client.target(serial)                       - Target a specific entity

Gumps:
  client.waitForGump(timeoutMs)               - Wait for any gump to appear
  client.gumpReply(gumpSerial, buttonId)      - Reply to a gump (REQUIRES both args)

Context / Popup Menus:
  client.menuPopupRequest(serial)             - Open context menu on entity
  client.waitForMenuPopupContent(timeoutMs)   - Wait for menu data to load
  client.menuPopupGetContent()                - Returns object with serial and items array
  client.menuPopupSendSelection(serial, index)- Click a menu option (REQUIRES both args)

Ignore List:
  client.ignoreObject(serial)                 - Add serial to ignore list
  client.isInIgnoreList(serial)               - Returns boolean
  client.clearIgnoreList()                    - Clear entire ignore list

Skills:
  client.getSkill(skillName)                  - Get skill info (not fully explored)

Items:
  client.waitForItemInContainer(?)            - Wait for item in container (not fully explored)

Map:
  client.getTile(?)                           - Get tile info (not fully explored)

UI:
  client.openPaperdoll(?)                     - Open paperdoll window

Abilities:
  client.setAbility(?)                        - Set ability (not fully explored)

Prompts:
  client.waitForPrompt(?)                     - Wait for prompt (not fully explored)


=====================================================
PLAYER — CONFIRMED METHODS
=====================================================

  player.useSkill(skillName)       - Use a skill by name (PascalCase, e.g. "AnimalTaming")
  player.say(text)                 - Say text in game
  player.walk(direction)           - Walk in a direction
  player.run(direction)            - Run in a direction
  player.attack(serial)            - Attack a mobile
  player.moveItem(?)               - Move an item (not fully explored)
  player.getSkill(skillName)       - Get skill info (not fully explored)
  player.setSkillLock(?)           - Set skill lock (not fully explored)
  player.toggleWarMode()           - Toggle war mode
  player.openDoor()                - Open a door
  player.setAbility(?)             - Set ability (not fully explored)


=====================================================
PLAYER — CONFIRMED PROPERTIES
=====================================================

Internal:
  player._tag                      - String tag
  player._serial                   - Player serial number
  player.client                    - Reference to client object

Position and appearance:
  player.direction                 - Facing direction (0-7)
  player.graphic                   - Body graphic ID (e.g. 400 = male human)
  player.map                       - Map/facet number (1 = Felucca/Trammel)

Inventory:
  player.backpack                  - Backpack object
  player.bank                      - Bank box (undefined if not open)

Status flags:
  player.isDead                    - Boolean
  player.isHidden                  - Boolean
  player.isPoisoned                - Boolean
  player.isParalyzed               - Boolean
  player.notoriety                 - Integer (1 = innocent)

Combat stats:
  player.hitChanceIncrease         - Integer
  player.defenseChanceIncrease     - Integer
  player.spellDamageIncrease       - Integer
  player.fasterCasting             - Integer
  player.fasterCastRecovery        - Integer

Resource stats:
  player.lowerManaCost             - Integer
  player.lowerReagentCost          - Integer

Not found in probes (may need different names):
  player.hits, player.hitsMax, player.stam, player.stamMax
  player.mana, player.manaMax, player.str, player.dex, player.int
  player.gold, player.weight, player.weightMax
  player.followers, player.followersMax, player.luck, player.ar
  player.x, player.y, player.z, player.name, player.serial
  player.hue, player.isAlive, player.warMode


=====================================================
JOURNAL — CONFIRMED METHODS
=====================================================

  journal.clear()                  - Clear journal entries
  journal.containsText(text)       - Returns boolean, checks if text exists
  journal.waitForText(text, ms)    - Wait for specific text (not fully explored)


=====================================================
GUMP — CONFIRMED STATIC MEMBERS
=====================================================

  Gump.findOrWait(timeoutMs)       - Find or wait for a gump, returns gump object
  Gump.last                        - Last gump object
  Gump.lastSerial                  - Serial of last gump (number, can be negative)
  Gump.exists(?)                   - Check if gump exists (not fully explored)
  Gump.closeAll()                  - Close all open gumps


=====================================================
NOTORIETY VALUES
=====================================================

  1 = Innocent (blue)
  2 = Friend (green)
  3 = Gray (wild animals, can attack)
  4 = Criminal (gray)
  5 = Enemy (orange)
  6 = Murderer (red)


=====================================================
PET CONTEXT MENU INDEXES
=====================================================

  0 = Rename
  1 = Command: Kill
  2 = Command: Follow
  3 = Command: Guard
  4 = Command: Stop
  5 = Command: Stay
  6 = Add Friend
  7 = Remove Friend
  8 = Transfer
  9 = Release


=====================================================
GUMP BUTTON IDS
=====================================================

  0 = Close / Cancel
  1 = Okay / Confirm


=====================================================
COMMON PATTERNS
=====================================================

Iterating mobiles safely:
  Mobiles from getMobiles() can be raw serial numbers OR objects.
  Always normalize:

  var mobiles = client.getMobiles();
  for (var i = 0; i < mobiles.length; i++) {
    var mob = mobiles[i];
    var serial = typeof mob === "number" ? mob : mob.serial;
  }


Journal polling pattern:
  journal.clear();
  // do action
  for (var i = 0; i < 60; i++) {
    sleep(500);
    if (journal.containsText("success text")) { /* success */ break; }
    if (journal.containsText("fail text")) { /* fail */ break; }
  }


Tame then release:
  player.useSkill("AnimalTaming");
  client.waitForTargetOpen(5000);
  client.target(animalSerial);
  // poll journal for success or fail

  client.menuPopupRequest(animalSerial);
  client.waitForMenuPopupContent(5000);
  client.menuPopupSendSelection(animalSerial, 9);
  sleep(2000);

  client.waitForGump(5000);
  client.gumpReply(Gump.lastSerial, 1);


Confirm a gump:
  client.waitForGump(5000);
  client.gumpReply(Gump.lastSerial, 1);


=====================================================
GOTCHAS AND LESSONS LEARNED
=====================================================

1. Most API calls need serials as first argument.
   menuPopupSendSelection(serial, index) and gumpReply(gumpSerial, buttonId)
   both require two arguments. Single argument calls will error.

2. getMobiles() returns mixed types.
   Always normalize: typeof mob === "number" ? mob : mob.serial

3. Gump.lastSerial can be negative.
   Normal due to unsigned int overflow. Still works correctly.

4. Always add sleep() after actions.
   The server needs time to respond before checking results.

5. Use try/catch liberally.
   API calls can throw on invalid serials or timing issues.

6. Ignore list is essential for loops.
   Prevents retargeting the same failed entity repeatedly.

7. Methods are not enumerable.
   Cannot discover methods with for..in or Object.getOwnPropertyNames.
   Must probe by testing typeof client.methodName === "function".

8. Skill names use PascalCase with no spaces.
   Examples: AnimalTaming, AnimalLore

9. Many player stat properties returned undefined in probes.
   hits, mana, stam, str, dex, int, gold, weight etc. may use
   different property names or may require calling a method first
   like client.getSkill() or requestStatus().

10. Classes exist but are not fully explored.
    Item, Mobile, Entity, Target, Journal are all available as
    classes but their methods need further probing.


=====================================================
STILL TO EXPLORE
=====================================================

- target object methods (target.open, target.cancel, etc.)
- Item class static methods (Item.find, Item.findBySerial, etc.)
- Mobile class static methods
- Entity class static methods
- client.getTile() arguments and return value
- client.getSkill() return structure
- player.getSkill() return structure
- player.setSkillLock() arguments
- player.moveItem() arguments
- player.walk() / player.run() direction values
- client.setAbility() arguments
- client.waitForPrompt() / prompt workflow
- client.waitForItemInContainer() arguments
- Gump instance methods (from Gump.findOrWait result)
- Gump.exists() arguments
- journal.waitForText() arguments
- How to read player HP, mana, stamina, stats
- How to find and interact with items
- How to open and read containers
- How to cast spells
- How to send raw packets
