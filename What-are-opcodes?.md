If you read the page on the .sb3 format, you may be confused as to what exactly opcodes are. Well, allow me to explain.

Opcodes are Scratch's internal way of representing lists, variables and blocks in general. Every single block that Scratch currently supports or has supported in the past (to maintain compatibility with .sb and .sb2 files) has an opcode, and when you click 'save', each block is translated into its opcode and put in the project.json file, as well as all the parameters it may come with.

Still confused? Fair enough. Let me demonstrate with an *example*.

Take this snippet of code (the angled backslashes have been replaced with apostrophes to not mess with the formatting); `{"opcode":"motion_gotoxy","next":"!*Nt,,6~#,L;4HM'G6'9","parent":"3dU46Yvm)HjoO{O'~~'y","inputs":{"X":[1,[4,"0"]],"Y":[1,[4,"0"]]},"fields":{},"shadow":false,"topLevel":false},"!*Nt,,6~#,L;4HM'G6'9":`

Ok, I know this looks very confusing, but follow along, ok?

You can ignore most of the fields in that snippet. Just focus on a couple things. Firstly, the `opcode` parameter looks familiar, doesn't it? That's because it's how Scratch internally represents the `go to x: () y: ()` block! Cool, eh? This squished form is called an 'opcode', and every single block, boolean, reporter, hat block and the like has a unique opcode. They all follow the same structure in name; 
* the group they're located in Scratch (e.g Motion or Control)
* an underscore
* the block's name with no fields, spaces, special characters and the like (so `go to x: () y: ()` becomes `motion_gotoxy`, just like in the snippet)

We can move on from the `opcode` parameter, and to the `inputs` parameter. This is the second parameter that really matters in this case. For blocks like this one which have input fields, Scratch has to represent them somehow internally, and this is how it's done. Let me just extract it; 

`"inputs":{"X":[1,[4,"0"]],"Y":[1,[4,"0"]]}`

You can clearly see the 'X' and 'Y' fields, just as how you'd expect them to be. You can also see that the number that's in the field in Scratch is surrounded by quotation marks! In Scratch's GUI, this block would be represented as `go to x: (0) y: (0)`, and if you take a look at the snippet, there is those same two 0s, surrounded in quotation marks.

Hopefully that example cleared things up. To summarise, opcodes are how Scratch internally represents blocks, and they are stored in the project.json file. Neato!
