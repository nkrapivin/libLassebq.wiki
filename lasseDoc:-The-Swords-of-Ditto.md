# lasseDoc: The Swords of Ditto

lasseDoc is a series of articles where I try to reverse-engineer GML scripts, I am sorry.

I kinda have a love-hate relationship with this game,

all I looked at are save/load/encryption scripts,

since I was mostly in an angry/frustrated mood while looking at them, I forgot most of the stuff, sorry!

## get_key_array
```js
/// @function get_key_array
/// @description Returns a static XOR table used in buffer_xor for string tables.
/// @returns {array} table

// Does it call any Runtime functions? If so, list them:
// @@NewGMLArray@@ (the array literal constructor)

// Does it call any GML scripts? If so, list them:
// no

// Does it reference any variables? If so, list them:
// no

// Any additional info you would like to list? If so, please do:
// oh boy it took awhile
// basically this table is used in a very simple modulo xor loop to dexor the string tables