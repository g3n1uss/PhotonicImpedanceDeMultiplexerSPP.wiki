Welcome to the OpticalDeMultiplexerSPP wiki!

# Introduction

In this project we design the optical [demultiplexer](https://en.wikipedia.org/wiki/Multiplexer), the device that takes a single light beam as input, splits it in the desired number of beams with a specified energy of every outgoing beam. The multiplexer solves the inverse and much easier problem - it takes many beams, sum the energy up and produce one outgoing beam.

You might say :"Wait, but we already have many electronic plexors, why do we need a new one?" The answer is the following. All electronic devices (as it obvious from their names) use electrons as carries, which is associated with huge heat loss. On the other hand, if we manage to replace electrons with photons, it would result in eliminating all these huge heat losses. It sounds very simple, then why do we still all this old electronics? Well, photons do not interact with each other, so it is difficult to control them. And that is why we need some kind of mediator allowing us to gain some control over electrons.

By the way, the whole idea of using photons instead of electrons is more-less unified in the task of building [an optical computer](https://en.wikipedia.org/wiki/Optical_computing), which would drastically speed up all the computations.

Now let's return to the question of gaining control over photons.  One of possible candidates to do so are so-called [Surface Plasmon Polaritons](https://en.wikipedia.org/wiki/Surface_plasmon_polariton).