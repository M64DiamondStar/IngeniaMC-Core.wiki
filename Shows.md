## Types

### Activator
_Spawns a redstone torch for the given amount of time on a specific location._

```
'1':
  Type: ACTIVATOR
  Location: ThemePark, 0, 0, 0
  Duration: 5
  Delay: 0
```


### Animatronic
_Plays the given animatronic (requires [Animatronics](https://www.spigotmc.org/resources/animatronics-animate-armorstands-1-8-1-19-3.36518/))_

```
'1':
  Type: ANIMATRONIC
  Name: anima
  Delay: 0
```


### Animatronic Group
_Basically the same as animatronic, but this plays a group_

```
'1':
  Type: ANIMATRONIC_GROUP
  Name: anima
  Delay: 0
```


### Falling Block
_Spawns a falling block which you can change the velocity of._

```
'1':
  Type: FALLING_BLOCK
  Location: ThemePark, 0, 0, 0
  Velocity: 0, 0, 0
  Block: STONE
  Delay: 0
```


### Fountain
_Spawns multiple falling blocks which you can change and randomize the velocity of._

```
'1':
  Type: FOUNTAIN
  Location: ThemePark, 0, 0, 0
  Velocity: 0, 0, 0
  Block: BLUE_STAINED_GLASS
  Length: 20
  Randomizer: 0
  Delay: 0
```


### Particle
_Spawns simple particles_

```
'1':
  Type: PARTICLE
  Location: ThemePark, 0, 0, 0
  Particle: SMOKE_NORMAL
  Amount: 1
  dX: 1
  dY: 1
  dZ: 1
  Force: false
  Delay: 0
```


### Particle Emitter
_Spawns simple particles for a specific duration._

```
'1':
  Type: PARTICLE_EMITTER
  Location: ThemePark, 0, 0, 0
  Particle: SMOKE_NORMAL
  Amount: 1
  dX: 1
  dY: 1
  dZ: 1
  Force: false
  Length: 20
  Delay: 0
```


### Particle Line
_Makes a line of particles that goes from one position to another with a specific speed._

```
'1':
  Type: PARTICLE_LINE
  FromLocation: ThemePark, 0, 0, 0
  ToLocation: ThemePark, 0, 3, 0
  Particle: SMOKE_NORMAL
  Amount: 1
  Speed: 1
  dX: 0
  dY: 0
  dZ: 0
  Force: false
  Delay: 0
```

### Set Block
_Sets a specific block at a specific location. It changes back to the normal block after some time_

```
'1':
  Type: SET_BLOCK
  Location: ThemePark, 0, 0, 0
  Block: STONE
  Duration: 100
  Delay: 0
  # Real: false
```


### Fill Block
_The same as Set Block, but affect a cuboid area from one coordinate to another._

```
'1':
  Type: FILL_BLOCK
  FromLocation: ThemePark, 0, 0, 0
  ToLocation: ThemePark, 3, 3, 3
  Block: STONE
  Duration: 100
  Delay: 0
```