Welcome to the PhotonicDeMultiplexerSPP wiki!

# Introduction

### What is this project about?

In this project we design the optical [demultiplexer](https://en.wikipedia.org/wiki/Multiplexer), device that takes a single light beam as input, splits it in several (known number of) beams each having some specific (desired) energy. The multiplexer solves the inverse, much easier problem - it takes many beams, sum them up into a single outgoing beam.

![Demultiplexer](https://github.com/g3n1uss/PhotonicImpedanceDeMultiplexerSPP/blob/master/pictures/demultiplexer.jpg)

You might say :"Wait, but we already have many electronic plexors, why do we need a new one?" The answer is the following. All electronic devices (as it is obvious from the adjective) use electrons as carries, which is associated with huge [heat losses](https://en.wikipedia.org/wiki/Joule_heating). On the other hand, if we manage to replace electrons with photons, it would result in eliminating all these heat losses. Sounds so simple, but then why do we still use all this "old" electronics? Well, photons do not interact with each other, so it is difficult to control them. And that is why we need some kind of mediator allowing to gain control over the photons.

By the way, the whole idea of using photons instead of electrons is more-less unified in the task of building an [optical computer](https://en.wikipedia.org/wiki/Optical_computing), which would drastically speed up all the computations. Some recent news related to the topic can be found [here](http://news.mit.edu/topic/optical-computing).

![Optical computer](http://www.wired.com/images_blogs/gadgetlab/2010/02/germanium-laser.jpg)

# Technical details. Physics

### What is SPP? Why do we need it?

Now let's return to the question of gaining control over the photons.  One of possible candidates to do so are so-called [Surface Plasmon Polaritons](https://en.wikipedia.org/wiki/Surface_plasmon_polariton). These are the waves propagating along metal-insulator interface. The range of possible applications is huge - from constructing [invisibility cloaks](https://books.google.com/books?id=oLbtAwAAQBAJ&pg=PA15&lpg=PA15&dq=invisibility+cloak+surface+plasmon+polariton&source=bl&ots=ZtD5xR-rpI&sig=1JIM440SSQQ0LIa4ptktURR7wfI&hl=en&sa=X&ved=0ahUKEwjc-N3CpbnKAhXI1R4KHX6oBz0Q6AEIIjAA#v=onepage&q=invisibility%20cloak%20surface%20plasmon%20polariton&f=false) to designing [optical data storages](http://www.nature.com/nature/journal/v424/n6950/full/nature01937.html). The typical picture of what is going on when SPP gets excited is presented on the following two pictures. The second one is basically a pretty version of the first one :)

![SPP1](https://upload.wikimedia.org/wikipedia/commons/d/d1/Sketch_of_surface_plasmon.png)

![SPP2](http://journals.aps.org/prb/article/10.1103/PhysRevB.90.201405/figures/1/medium)

The next question is how exactly does SPP allow to control the photons? The story is the following. When a beam of light falls on a metal-dielectric interface, parameters of the system (inclination angle, light source, properties of metal/dielectric) can be chosen in a way that the incident beam transforms into SPP. Next by varying the profile of surface (relief grating) or by changing internal properties of the material (impedance grating) it is possible to re-radiate this SPP into several beams in the controlled way. In this project we follow the second option.

## Geometry of the problem. Diffraction? - Yes.

The geometry of the problem is presented on the following picture.

![Geometry](https://github.com/g3n1uss/OpticalImpedanceDeMultiplexerSPP/blob/master/pictures/isol_res_1.png)

The incident wave with a wave vector `k` falls at the angle `theta` on the impedance grating with a reciprocal lattice vector `g`. The surface plasmon polariton will be excited if `k_t+r g=q_{SPP}~k`. If it happens we observe the SPP resonance. Next, one can totally suppress the reflection and then re-emit the wave on the other side of a film (invisibility clock :)) or re-radiate SPP on the same side while controlling energy of every diffracted spectra. On the above picture we see the resonance in 1st order, but depending on the parameters of incident wave and properties of the metal surface one can get the resonance in any order. For example, the resonance in -3rd order is shown on the following picture.

![Resonance in `-3`rd order](https://github.com/g3n1uss/PhotonicImpedanceDeMultiplexerSPP/blob/master/pictures/isol_res_-3.png)


If you think that it is all about diffraction, you are right, but not a regular one - the **resonance diffraction**. This one has its own theory and rules. Finding the diffracted spectra while knowing the incoming one is the standard diffraction problem. On the other hand, we want to find properties of the surface (impedance grating) realizing a given energy distribution between outgoing waves. This is called the inverse diffraction problem, so yes the whole project is basically solving the inverse resonance diffraction problem.

# Technical details. Programming. Math (no)

## Just a simple diffraction? Not really? Algorithm.

The idea of this project is implementing kind of diffraction on steroids: first of all, we solve the inverse resonance diffraction problem, which gives an approximate solution, impedance grating `xi^0` as a function of outgoing energy fluxes `s_n`. This is a well-defined mathematical problem and its solutions involves several pages of complex analysis and linear algebra. Second, we construct a functional, which would have a minimum at the point, where the problem has the exact solution. Finally, we minimize the functional and obtain the desired grating `xi^f` that realizes the desired distribution of energy between outgoing waves.