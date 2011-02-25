Graphics Exchanger is a python tool for Windows and Linux to more easily edit resources of ROMs.

Originally I made this to aide in translating [[Pokemon mini]] ROMs, like a friend of mine and I have started to do. But like all things I decide to make, I made it modular! So it can be expanded to other systems.

The system uses [[.rpl|Rpl]] files (stands for replacement) to address how and where to replace resources. It's somewhat based on css styling, but with C-style structs, and sub-structs. Basically the spec was just a random idea though (as per usual), but I think it's pretty sexy!

Starting with git at v7 only. :( I'm not too used to using version control, but it's such a nice way to make things, so I switched over to it now.

If you'd like to learn more about the [[rpl|Rpl]] spec, [[click here|Rpl]].

If you link gfxchgr in /bin or something, you can set the environment variable GFXCHGR_DIR to the path where its resources are.

# Modules
* [[Standard]]
* [[Pokemon mini]]