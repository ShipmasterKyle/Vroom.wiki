If you've used Scratch 3.0 before, you may be familiar with the .sb3 format. It's how Scratch 3.0 projects are stored, yes? Well, let me tell you something. **The .sb3 format is a complete and utter lie.** 



Shocking, I know. The truth is, a Scratch project is just a glorified .zip. Try it for yourself! Grab a .sb3 project and rename the file extension (the thing after the .) from .sb3 to .zip, then double click the new folder. What you'll see inside are a few things;
* A bunch of .svg files; these are images.
* A bunch of .wav files; these are music files.
* A project.json file, which is what Vroom *really* cares about.

You see, project.json is where the project's code is stored. So, if you want to create a Scratch -> JS converter, per se, then that's probably the place you want to start. But clicking into it, it's all a mess! You might recognize *some* variables and block names, but the rest is a blur. Don't worry, there is still some logic to this. What you're seeing are 'opcodes'.