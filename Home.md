Welcome to the fancy wiki!

##Design and developement
Sofar Fancy has been developed as a private hobby, in a 'from the ground up' manner without researching the common art of physics simulation. 

The codes style and standard is currently chaotic, but as the project is released to open source view I will be trying to improve on this.

`bench/creation.js` is where the figments are being built. They mostly use a couple of 
unruly functions in figment/construct.js which set particles into basic orbits 
in a plane or randomised spherical area around an attractor.

`bench/instructor.js` is tying together the various bits of the system

`threeJS` library is used to handle all rendering
