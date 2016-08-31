# Coding  
## Naming
## Lua
To log from lua use 
`ModUtils.ULog`, `ModUtils.ULogWarning`, `ModUtils.ULogError` (uses a default channel) or 
`ModUtils.ULogChannel`, `ModUtils.ULogWarningChannel`, `ModUtils.ULogErrorChannel` lets you specify a channel.

## C Sharp
Use UberLogger instead of Unity's standard by using the following commands 
`Debug.ULogChannel`, `Debug.ULogWarningChannel`, `Debug.ULogErrorChannel` instead of `Debug.Log`.

# Music
We cannot accept any uncompressed audio files. Please make sure any audio files is .OGG  

# Artwork
## Art PR Guideline
When submitting a PR changing art, please follow these guidelines below. These make it easier for Gatekeepers/Art Critics to judge, streamlining the process, and also hopefully avoid hurt feelings because everyone knows what to expect.

These are aimed at sprite changes, but a similar guideline - within common sense - applies to sound and other art.

1) Replace **one sprite per PR**. This allows a decision on a case-to-case basis

2) Until further notice, **all sprites are liable to be replaced**.  
2a) When replacing a sprite that is not an obvious placeholder, **give some indication why your sprite is better** than what's in place. Art is subjective so it's worth making your case to convince unbelievers.  
2b) Sprites are not likely to be replaced unless they are ...  
... placeholders  
... outdated in function  
... jarringly inconsistent with other sprites

4) **Include screenshots** of how the art looks in-game. It can be hard to judge how something looks from the spritesheet only.

5) **The community is king**. If there is a community consensus that the sprite you made is better, then it'll be merged even if the old sprite wasn't obsolete. **So show your artwork!**  
5a) As a common courtesy, if they are still around, it's good to discuss with the author of the old sprite.

## Pixels Per Unit
Our pixels per unit is 64. That means that each tile is 64 x 64. If you make a sprite, keep it a factor of 64 if it is larger than one tile.

![Pixel Per Unit Example](http://i.imgur.com/jwCTaAM.png)

## Shading and Lighting Tips

To help everyone's sprites work together try to make the 'world light' come from north/up, this way sprites won't feel inverted (a box won't turn into a hole and pits won't be hills). 

![Light direction - North good, West not so good](http://i.imgur.com/yIqbL52.png)