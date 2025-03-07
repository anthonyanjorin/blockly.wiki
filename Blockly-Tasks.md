# My Simple World

## What you're to achieve
Edit `0: my simple world` to create a sunflower that looks like this:

<img width="170" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/88ff66ed-9aa2-4f14-8f68-6a9b6845186d">

## What you're to learn
* How to create blocks in the world
* Get used to using the editor (moving around, `ctrl+space`, pressing the yellow bulb for intentions, `ctrl+z`)
* How to *execute* the program via an intention
* Understand all the attributes of a block
* Understand the coordinate system of the world (... blocks down, ... blocks right)

## Teaser for the next task:
Although the sunflower looks nice, it can't be dragged as a single object:

<img width="268" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/dfdf178a-929d-4561-b2a1-8b261a10e88e">

How can we fix this?

# My Easy World

## What you're to achieve
Edit `1: my easy world` to create a row of sunflowers that looks like this:

<img width="272" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/5c2ff14c-7171-4da8-8f7a-85b73755f6f9">

Correct the sunflower shape type so the row of sunflowers now looks like this:

<img width="271" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/e85b1c65-48f0-4a8b-8247-c2c080a304dd">

## What you're to learn
* How to create and use your own shapes by defining *types*
* How to create multiple shapes (just like blocks)
* Understand that you can now drag sunflower *objects* around without separating their petals.
* Understand that changing the common type of multiple objects changes all of them consistently.

## Teaser for the next task
A sunflower is not a complete sunflower plant...

# My Flower World
Edit `2: my flower world` until you obtain roughly the following:

<img width="271" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/0060e3ba-2570-4e2a-9454-c5b35caa7fd3">

## What you're to learn
* Using simpler types as part of other more complex types (composition)
* Reusing the same type in different types
* Understand how imports work

## Teaser for the next task
What's with that strange `sticky` attribute? And `movable`?  What can we do with these attributes?

# My Paint World

## What you're to achieve
Edit `3: my paint world` until you have three *pens* that can be used to draw pictures such as below:

<img width="574" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/6dfd5083-cd3a-43e9-822e-df45bd58f19e">

## What you're to learn
* Understand how `sticky/non sticky` affects the runtime behaviour of blocks (and the shapes they're in).
* Understand how `movable/fixed` affects the runtime behaviour of blocks.  Why does `fixed` and `sticky` still make sense?
* Understand that some attributes (`movable`) of an object can be ignored/overridden when it is part of an aggregate.

# My Flower + Paint World  

You can now combine the previous world with the rainbow pen so the following picture can be drawn:

<img width="533" alt="image" src="https://github.com/anthonyanjorin/blockly/assets/6302793/15831add-59bf-4602-873f-7dcb28c5a651">


# My Fractal World

A fractal is a shape that is made up of smaller copies of itself.
We can make so called _box fractals_ as shapes consisting of blocks and copies of the same shape.
Such a definition is _recursive_ in the sense that it is defined in terms of itself :)

Take a look at `5: my fractal world` and show the world:

<img width="401" alt="image" src="https://github.com/user-attachments/assets/e6f50632-cc7e-4bf8-a94e-1e2d10b892d4" />

Try to understand the definition of this fractal - look closely at the shape and notice how the top left block is a replica of the shape.
As random colours are used in the definition, however, the similarity does not include the exact colours of blocks.

Once you've wrapped your head around this, try to come up with the definitions for the following box fractals:

## Staircase fractal

<img width="401" alt="image" src="https://github.com/user-attachments/assets/d6744455-9dda-40b7-9b69-0873d9a51aca" />

## Diagonal fractal

<img width="401" alt="image" src="https://github.com/user-attachments/assets/cfc1ec67-cf9e-4a27-a6ca-58460b19fc16" />

## K fractal

<img width="596" alt="image" src="https://github.com/user-attachments/assets/99a7e4ac-b1b2-4a13-b9fb-522ee607cc91" />

## Sierpinski triangle

<img width="399" alt="image" src="https://github.com/user-attachments/assets/26cd393c-2213-407f-92bd-331c76e8bad1" />

## Vicsek snowflake

<img width="601" alt="image" src="https://github.com/user-attachments/assets/ecff822e-2c3e-42e1-ad55-3470b49f3708" />

## Vicsek cross

<img width="601" alt="image" src="https://github.com/user-attachments/assets/87cf8ea5-5582-4dab-9724-5195ee57ae8d" />

## Sierpinski carpet

<img width="601" alt="image" src="https://github.com/user-attachments/assets/6f9fa6b9-9f22-46f1-9e31-97090764e568" />


How about trying to create your very own box fractal?

