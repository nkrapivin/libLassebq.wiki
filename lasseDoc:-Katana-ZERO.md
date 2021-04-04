# lasseDoc: Katana ZERO

lasseDoc is a series of articles where I try to reverse-engineer GML scripts, I am sorry.

I mostly use GHIDRA and static analysis, but if the script is huge, I use `Before` hooks in libLassebq.

(`Before` hooks are neat, please don't underrate them!)

## room_transition
```js
/// @function room_transition(roomIndex,transitionType)
/// @param {room} roomIndex Room to transition to
/// @param {real} transitionType Transition type to use
/// @returns nothing

// Does it call any Runtime functions? If so, list them:
// instance_create_layer

// Does it call any GML scripts? If so, list them:
// [compatibility] instance_create

// Does it reference any variables? If so, list them:
// seems like no, it only cares about the arguments??? not sure.

// Any additional info you would like to list? If so, please do:
// transitionType valid values:
// 2 - the 'wave' comes from down to up
// 1 - the 'wave' comes from right to left (also the default when the value is invalid)
```

## draw_bg_parallax
```js
/// @function draw_bg_parallax(sprIndex,imgIndex,x,y,xscale,yscale,depth)
/// @param {sprite} sprIndex Sprite index to use (be it a compatibility-bg-sprite or an actual sprite)
/// @param {real} imgIndex Weird, this is draw_bg_parallax, why would it need an image index?! Oh well...
/// @param {real} x meow
/// @param {real} y do i need to explain this?
/// @param {real} xscale scale x factor
/// @param {real} yscale scale y factor
/// @param {real} depth Depth effect scaler. Must be a negative value for the background effect to work
/// @returns nothing

// Does it call any Runtime functions? If so, list them:
// draw_sprite_ext
// sprite_get_width
// sprite_get_height

// Does it call any GML scripts? If so, list them:
// seems to be no calls, I may be wrong, YYC is hell.

// Does it reference any variables? If so, list them:
// global.xview
// global.yview
// global.hview
// global.wview
// self.new_center_x
// self.new_center_y

// Any additional info you would like to list? If so, please do:
// So yeah, it cares about the camera position, so you can't just set random x/y and expect it to work
// I'd suggest putting a Before hook on the script and observing the arguments.
```

## generate_hash
```js
/// @function generate_hash()
/// @description Takes the current random seed and generates a string that maps to this hash.
/// @returns {string} hash

// Does it call any Runtime functions? If so, list them:
// random_get_seed
// lots of string_ functions like string_copy, string_insert, etc

// Does it call any GML scripts? If so, list them:
// seems to be no calls, I may be wrong, YYC is hell.

// Does it reference any variables? If so, list them:
// only local variables used in various loops.

// Any additional info you would like to list? If so, please do:
// The script itself doesn't get any GML variables
// Uh.. all the magic happens in the save/load scripts
// They load the data, do something with it, call random_set_seed, call generate_hash() and compare the hash.
// If the seeds generated were wrong, it goes to rm_loadfail which forces you into deleting your savefile :p
```

## clear_screen
```js
/// @function clear_screen()
/// @description Destroys effect objects and stops sounds.
/// @returns nothing

// Does it call any Runtime functions? If so, list them:
// instance_create_depth
// instance_destroy
// audio_stop_sound
// YYWithIterator Constructor/Destructor (aka the with() statement)

// Does it call any GML scripts? If so, list them:
// [compatibility] instance_create

// Does it reference any variables? If so, list them:
// seems like no

// Any additional info you would like to list? If so, please do:
// Well yeah it's just a bunch of with (obj_some_effect) instance_destroy(); lines
// +audio_stop_sound at the end
// also seems to create an instance of some object, unknown which one cuz GHIDRA bugged at me.
```