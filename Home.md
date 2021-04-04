Welcome to the neogradcss wiki!

## Get Started

NeoGrad is a SCSS library and CSS code generator for creating buttons and divs with effects on your website. You can start using NeoGrad by downloading the code from this github and add it to your projects or you can use our Builder You can choose your effect by clicking on the following steps and copy code and add to your css file without downloading anything.

If you choose to use NeoGrad by download you can add only one line code for your button in the class name. This code looks like this:

`<button class='btn btn-rect-4 btn-round-2 btn-neograd color-blue'>Button</button>`

The code is created in this easy following steps:

`class='btn-shape-size shape btn-radius-size-radiusType of radius btn-type color-colorName'`

All code for NeoGrad is available on this Github you can download this code and start creating

When you want to use NeoGrad without downloading additional files, just use the Builder which generates the code for you to copy. You can then edit it according to your own ideas

Example of generate code for blue gradient button

`.button {width: 150px; height: 75px; border-radius: 5px; color: #000; background: linear-gradient(to left, hsl(218, 100%, 68%), hsl(218, 100%, 48%)); border: none; transition: all 200ms ease-in-out; } .button:hover { box-shadow: inset -3px 3px 10px hsl(218, 100%, 68%), inset 3px -3px 10px hsl(218, 100%, 48%); }`

Check out the next steps of the documentation to see what NeoGrad offers.

## Shapes

NeoGrad has 4 type of shape which you can use.

Rectangle, long rectangle, square, circle

Chose your shape and add at the beginnig of your code

`<button class='btn btn-square'>Square</button>`
`<button class='btn btn-rect'>Rectangle</button>`
`<button class='btn btn-long-rect'>Long Rectangle</button>`
`<button class='btn btn-circle'>Circle</button>`

For every shape, you have to choose the size. You can do it by adding a suffix to your shape code f.e btn-square-4

**Sizes** to chose are according to this table:

`Name	Suffix	Square	Rect	Long Rect	Circle`
`Mini	`
`-1`

`w: 30px;`
`h: 30px;`

`w: 30px;`

`h: 15px;`

`w: 40px;`
`h: 10px;`

`w: 30px;`
`h: 30px;`

`Little	-2	w: 50px;`
`h: 50px;`

`w: 50px;`
`h: 25px;`

`w: 80px;`
`h: 20px;`

`w: 50px;`
`h: 50px;`

`Small	-3	w: 75px;`
`h: 75px;`

`w: 80px;`
`h: 40px;`

`w: 120px;`
`h: 30px;`

`w: 75px;`
`h: 75px;`

`Medium	-4	w: 100px;`
`h: 100px;`

`w: 100px;`
`h: 50px;`

`w: 160px;`
`h: 40px;`

`w: 100px;`
`h: 100px;`

`Big	-5	w: 150px;`
`h: 150px;`

`w: 150px;`
`h: 75px;`

`w: 200px;`
`h: 50px;`

`w: 125px;`
`h: 125px;`

`Large	-6	w: 200px;`
`h: 200px;`

`w: 200px;`
`h: 100px;`

`w: 240px;`
`h: 60px;`

`w: 150px;`
`h: 150px;`

`Huge	-7	w: 300px;`
`h: 300px;`

`w: 250px;`
`h: 125px;`

`w: 320px;`
`h: 80px;`

`w: 200px;`
`h: 200px;`


