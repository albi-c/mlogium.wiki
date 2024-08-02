## Variables
*all builtin variables are constants, unless specified otherwise*
- `@this` - reference to the executing processor
- `@thisx`, `@thisy` - coordinates of the executing processor
- `@ipt` - instructions per tick of the executing processor
- `@timescale` - time rate, scaled by using overdrive blocks
- `@counter` - index of the next instruction to be executed
- `@links` - number of blocks linked to the executing processor
- `@unit` - the currently selected unit, *not constant*
- `@time` - the current time, in seconds
- `@tick` - the current tick
- `@second` - second of the current time
- `@minute` - minute of the current time
- `@waveNumber` - number of the current wave
- `@waveTime` - remaining time to the next wave
- `@mapw`, `@maph` - dimensions of the map
- `@ctrlProcessor`, `@ctrlPlayer`, `@ctrlCommand`
- `@solid` - BlockType specifying a solid block
- `true` - a truthy value (1)
- `false` - a falsy value (0)
- `null`
- `_` - a value used for discarding results, any type can be assigned

## Special values
- `ExternBlock` - creates references to linked blocks - for example `ExternBlock::message1`

## Special functions
- `typeof(value)` - Get the type of a value.
- `#import(name: str)` - Return an anonymous namespace with the imported file. Use the `std:` prefix to import from the standard library.
- `#use(namespace)` - Import a namespace into the current scope.
- `#static_assert(cond: num, message: str)` - Assert than `cond` is truthy at compile time.

## Mathematical functions
`max`, `min`, `angle`, `len`, `noise`, `abs`, `log`, `log10`, `floor`, `ceil`, `sqrt`, `rand`,  
`sin`, `cos`, `tan`, `asin`, `acos`, `atan`

## Enums
*value lists for long enums are [here](https://github.com/albi-c/mlogium/blob/master/mlogium/enums.py)*  
*hyphens in value names are replaced with underscores for access - `ItemType::surge_alloy` -> `@surge-alloy`*
- `BlockType` - *ENUM_BLOCKS*
- `ItemType` - *ENUM_ITEMS*
- `LiquidType` - *ENUM_LIQUIDS*
- `UnitType` - *ENUM_UNITS*
- `Team` - derelict, sharded, crux, malis
- `RadarFilter` - any, enemy, ally, player, attacker, flying, boss, ground
- `RadarSort` - distance, health, shield, armor, maxHealth
- `LocateType` - core, storage, generator, turret, factory, repair, battery, reactor
- `Status` - *ENUM_STATUS*
- `Property` - x, y, rotation, flag, health, totalPower
- `Weather` - snowing, rain, sandstorm, sporestorm, fog, suspend-particles
- `MarkerType` - shapeText, point, shape, text, line, texture, quad

## Functions and subcommand functions
- `read(memory_cell: Block, address: num) -> num`
- `write(address: num, memory_cell: Block, value: num)`
- `draw`
  - `clear(red: num, green: num, blue: num)`
  - `color(red: num, green: num, blue: num, alpha: num)`
  - `col(color: num)`
  - `stroke(width: num)`
  - `line(x1: num, y1: num, x2: num, y2: num)`
  - `rect(x: num, y: num, width: num, height: num)`
  - `lineRect(x: num, y: num, width: num, height: num)`
  - `poly(x: num, y: num, sides: num, radius: num, rotation: num)`
  - `linePoly(x: num, y: num, sides: num, radius: num, rotation: num)`
  - `triangle(x1: num, y1: num, x2: num, y2: num, x3: num, y3: num)`
  - `image(x: num, y: num, image: Content, size: num, rotation: num)`
- `print(value: any)`
- `format(value: any)`

- `drawflush(display: Block)`
- `printflush(message: Block)`
- `getlink(index: num) -> Block`
- `control`
  - `enabled(block: Block, enabled: num)`
  - `shoot(turret: Block, x: num, y: num, shoot: num)`
  - `shootp(turret: Block, unit: Unit, shoot: num)`
  - `config(block: Block, configuration: Content)`
  - `color(block: Block, color: num)`
- `radar(filter1: RadarFilter, filter2: RadarFilter, filter3: RadarFilter, sort: RadarSort, turret: Block, param: num) -> Unit`
- `sensor`
  - `controlled(object: Block | Unit) -> Controller`
  - `controller(object: Block | Unit) -> Block | Unit`
  - `firstItem(object: Block | Unit) -> ItemType`
  - `team(object: Block | Unit) -> Team`
  - `name(object: Block | Unit) -> str`
  - `payloadType(object: Block | Unit) -> Block | Unit`
  - `config(object: Block | Unit) -> Content`
  - `<property>(object: Block | Unit) -> num`
    - *all item and liquid types*
    - totalItems, totalLiquids, totalPower, itemCapacity, powerCapacity, powerNetStored,
      powerNetCapacity, powerNetIn, powerNetOut, ammo, ammoCapacity, health, maxHealth,
      heat, efficiency, progress, timescale, rotation, x, y, shootX, shootY, size, dead,
      range, shooting, boosting, mineX, mineY, mining, speed, type, flag, payloadCount,
      enabled, color
- `lookup`
  - `block(index: num) -> BlockType`
  - `unit(index: num) -> UnitType`
  - `item(index: num) -> ItemType`
  - `liquid(index: num) -> LiquidType`
- `packcolor(red: num, green: num, blue: num, alpha: num)`
- `wait(seconds: num)`
- `stop()`
- `end()`
- `ubind(type: UnitType)`
- `ucontrol`
  - `idle()`
  - `stop()`
  - `move(x: num, y: num)`
  - `approach(x: num, y: num, distance: num)`
  - `pathfind(x: num, y: num)`
  - `autoPathfind()`
  - `boost(boosting: num)`
  - `target(x: num, y: num, shoot: num)`
  - `targetp(unit: Unit, shoot: num)`
  - `itemDrop(dst: Block, amount: num)`
  - `itemTake(src: Block, item: ItemType, amount: num)`
  - `payDrop()`
  - `payTake(take_units: num)`
  - `mine(x: num, y: num)`
  - `flag(flag: num)`
  - `build(x: num, y: num, block: BlockType, rotation: num, configuration: Content | Block)`
  - `getBlock(x: num, y: num, param: num) -> (BlockType, Block)`
  - `within(x: num, y: num, distance: num) -> num`
- `uradar(radar(filter1: RadarFilter, filter2: RadarFilter, filter3: RadarFilter, sort: RadarSort, param: num) -> Unit`
- `ulocate`
  - `ore(type: BlockType, param: num) -> (num, num, num)`
  - `building(type: LocateType, param: num) -> (num, num, num, Block)`
  - `spawn() -> (num, num, num, Block)`
  - `damaged() -> (num, num, num, Block)`
### World processor
- `getblock`
  - `floor(x: num, y: num) -> Block`
  - `ore(x: num, y: num) -> Block`
  - `block(x: num, y: num) -> Block`
  - `building(x: num, y: num) -> Block`
- `setblock`
  - `floor(type: BlockType, x: num, y: num)`
  - `ore(type: BlockType, x: num, y: num)`
  - `block(type: BlockType, x: num, y: num, team: Team, rotation: num)`
- `spawn(type: UnitType, x: num, y: num, rotation: num, team: Team) -> Unit`
- `status`
  - `apply(status: Status, unit: Unit, duration: num)`
  - `clear(status: Status, unit: Unit)`
- `weathersense(weather: Weather) -> num`
- `weatherset(weather: Weather, state: num)`
- `spawnwave(x: num, y: num, natural: num)`
- `setrule`
  - `mapArea(x: num, y: num, width: num, height: num)`
  - `<rule>(value: num)`
    - currentWaveTimer, waveTimer, waves, wave, waveSpacing, waveSending, attackMode,
      enemyCoreBuildRadius, dropZoneRadius, unitCap, lighting, ambientLight, solarMultiplier
  - `<rule>(value: num, team: Team)`
    - buildSpeed, unitHealth, unitBuildSpeed, unitCost, unitDamage, blockHealth, blockDamage,
      rtsMiNWeight, rtsMinSquad
- `message`
  - `notify()`
  - `announce(time: num)`
  - `toast(time: num)`
  - `mission()`
- `cutscene`
  - `pan(x: num, y: num, time: num)`
  - `zoom(zoom: num)`
  - `stop()`
- `effect`
  - `<effect>(x: num, y: num)`
    - warn, cross, spawn, bubble
  - `<effect>(x: num, y: num, size_or_direction: num)`
    - placeBlock, placeBlockSpark, breakBlock, smokeSmall, smokeBig, explosion
  - `<effect>(x: num, y: num, color: num)`
    - smokeCloud, vapor, hit, hitSquare, spark, sparkBig, drill, drillBig,
      smokePuff, sparkExplosion
  - `<effect>(x: num, y: num, size_or_direction: num, color: num)`
    - trail, breakProp, shootSmall, shootBig, smokeColor, smokeSquare, smokeSquareBig,
      sparkShoot, sparkShootBig, lightBlock, crossExplosion, wave
  - `blockFall(x: num, y: num, block: Block)`
- `explosion(team: Team, x: num, y: num, radius: num, damage: num, air: num, ground: num, pierce: num)`
- `setrate(ipt: num)`
- `fetch`
  - `unit(team: Team, index: num) -> Unit`
  - `player(team: Team, index: num) -> Player`
  - `core(team: Team, index: num) -> Block`
  - `build(team: Team, index: num, type: BlockType) -> Block`
  - `unitCount(team: team) -> num`
  - `playerCount(team: team) -> num`
  - `coreCount(team: team) -> num`
  - `buildCount(team: team, type: BlockType) -> num`
- `getflag(flag: str) -> num`
- `setflag(flag: str, value: num)`
- `setprop(property: Property | ItemType | LiquidType, object: Block | Unit, value: num)`
- `makemarker(type: MarkerType, id: num, x: num, y: num, replace: num)`
- `setmarker`
  - `remove(id: num)`
  - `world(id: num, enabled: num)`
  - `minimap(id: num, enabled: num)`
  - `autoscale(id: num, enabled: num)`
  - `pos(id: num, x: num, y: num)`
  - `endPos(id: num, x: num, y: num)`
  - `drawLayer(id: num, layer: num)`
  - `color(id: num, color: num)`
  - `radius(id: num, radius: num)`
  - `stroke(id: num, width: num)`
  - `rotation(id: num, angle: num)`
  - `shape(id: num, sides: num, fill: num, outline: num)`
  - `arc(id: num, start: num, end: num)`
  - `flushText(id: num, fetch: num)`
  - `fontSize(id: num, size: num)`
  - `textHeight(id: num, height: num)`
  - `labelFlags(id: num, background: num, outline: num)`
  - `texture(id: num, printFlush: num, name: str)`
  - `textureSize(id: num, width: num, height: num)`
  - `posi(id: num, index: num, x: num, y: num)`
  - `uvi(id: num, index: num, x: num, y: num)`
  - `colori(id: num, index: num, color: num)`
- `localeprint(name: str)`
