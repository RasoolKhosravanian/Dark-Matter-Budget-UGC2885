# Dark Matter Budget

**How much mass does a galaxy's speed need, and how much of it can I actually see?**

A small System Dynamics model of one galaxy, UGC 2885 (also called Rubin's Galaxy), and two 3D animations that show the model running.
By Rasool Khosravanian.

## Please ask first

This is my own work, and this repository is public so that people can read it. If you'd like to reuse any part of it (the model, the text, the figures or the animations), please ask me before you do. The easiest way is to open an issue on this repository, or to message me through my GitHub profile.

Reading it is welcome. GitHub's own terms also let people view and fork public repositories, and I'm fine with that. Any other use needs my permission. The `LICENSE` file says the same.

The data in `data/` are not mine. They come from SPARC and from Rubin, Ford and Thonnard, and they keep their own terms. Please credit them.

## The idea

Stars go around the middle of a galaxy. The faster they go, the more mass must be pulling on them. So a measured speed tells me how much mass sits inside each orbit. Then I count the stars and the gas. In almost every galaxy, the speed asks for far more mass than I can see.

The model walks outward from the centre, one small step at a time, and keeps two tallies: the mass the speed needs, and the mass I see. The difference is the **unseen mass**. In the standard picture, that is dark matter.

It does not prove that dark matter exists. It shows how much mass it would take, and where it would have to be.

## Watch

[![Animation 1](figures/animation-1-frame.png)](animations/Animation%201%20Speed%20Match.mp4)

**Animation 1, does the speed I calculate match the speed I measure?** Two copies of the galaxy. On the left there is only visible matter, on the right I've added the unseen mass. The dial under each one shows the speed I calculate from the mass in that picture, and the white marker is the measured speed.

[![Animation 2](figures/animation-2-frame.png)](animations/Animation%202%20Mass%20Needed.mp4)

**Animation 2, how much mass does this speed need?** Measure the speed, count the visible mass, inject the missing mass until the bar reaches its target, and check the speed.

**The SD panel.** In both animations, the panel on the right is the System Dynamics model itself, drawn as a diagram and running live: the three stocks filling up as the walk moves outward, the ring rates flowing in, the unseen mass, the injected-fraction switch, and the equations with today's numbers underneath. It uses exactly the same numbers as the 3D picture beside it.

Colours: orange and gold are stars, blue is gas, purple is the unseen mass, and the green star is the one whose speed I'm measuring. Click a picture to open the video.

**One honest warning.** The unseen mass is defined as the needed mass minus the visible mass. So when all of it is put in, the calculated speed has to equal the measured speed. The match is built in. The animations show how much it takes, not that it's real. They are also schematic: the particles follow the model's mass profiles, but this is not a hydrodynamic simulation.

## The numbers for UGC 2885

Stellar mass-to-light ratio 0.5 for the disk and 0.7 for the bulge. Masses in billions of solar masses, speeds in km/s.

| radius (kpc) | measured speed | speed from visible mass | needed mass | visible mass | unseen mass | unseen share |
|---|---|---|---|---|---|---|
| 5 | 257 | 220 | 77 | 56 | 20 | 26% |
| 10 | 263 | 209 | 161 | 101 | 60 | 37% |
| 20 | 283 | 191 | 372 | 169 | 202 | 54% |
| 40 | 281 | 169 | 736 | 265 | 471 | 64% |
| 60 | 298 | 156 | 1239 | 338 | 901 | 73% |
| 74 | 298 | 145 | 1528 | 364 | 1164 | 76% |

The measured speed stays flat while the speed the visible matter could give keeps falling. For the speed to stay flat, the needed mass has to keep growing roughly in step with the radius, and the visible mass can't follow.

## How the model works

Time is replaced by radius. The run starts at the centre and goes outward in steps of 1/16 kpc.

* Three stocks add up the visible mass inside the radius: bulge stars, disk stars and gas. Each step adds one thin ring to each of them.
* The needed mass is `speed x speed x radius / G`, for a round galaxy.
* Unseen mass = needed mass minus visible mass.
* A switch, **Injected fraction**, puts in 0 to 100% of the unseen mass. At 0 you get the speed from visible matter alone. At 1 you get the measured speed.

The equations, in the order the panel shows them:

```
every step      stock = stock + ring rate x 0.0625 kpc
ring rate       M/L x ( v2(r+dr) x (r+dr) - v2(r) x r ) / G / dr
visible mass    bulge + disk + gas
needed mass     v_observed^2 x r / G
unseen mass     needed mass - visible mass
injected        f x unseen mass
speed           sqrt( (visible + f x unseen) x G / r )
match gap       measured speed - calculated speed
```

Open `vensim/Dark Matter Budget UGC02885.mdl` in Vensim and run it. Look at Needed mass, Visible mass, Unseen mass, Unseen share and Speed from visible plus injected. The whole story, with the limits, is in `docs/Dark Matter Budget Model Details.docx`.

## What you should know before you trust any of it

* **The stellar mass-to-light ratio is a choice, and it moves the answer.** At 74 kpc the unseen share is 82% with a ratio of 0.3 for the disk and 62% with 1.0. At 1.0 the visible mass already exceeds what the speed allows at 10 kpc, so that value is too high for this galaxy. The outer unseen mass stays large in every case.
* **Gas I may be missing.** A 2024 study found a very large amount of molecular gas in this galaxy. SPARC doesn't include it and I didn't use it. If it holds, the unseen share is smaller.
* **Round-galaxy estimate.** It is exact only for a sphere. For a disk it can be off by tens of percent.
* **I read the Rubin table by eye** from a page image. Please check it.
* **One galaxy, no history.** The model doesn't know how the galaxy formed.
* **I haven't opened the Vensim file in Vensim.** I checked its equations with a separate small evaluator and they agree with my own calculation. If Vensim shows an error, please open an issue and tell me what it says.
* **The animation scripts are not in this repository.** Ask me if you'd like to see them.

## Files

```
vensim/       the Vensim model (time means radius)
animations/   the two 3D animations with the SD panel (mp4)
docs/         the model in detail, in Word
data/         the UGC 2885 speeds and where they come from
figures/      frames from the animations
```

## Credits

Data: Lelli, McGaugh & Schombert (2016), SPARC, AJ 152, 157. Rubin, Ford & Thonnard (1980), ApJ 238, 471. Rubin, Ford & Thonnard (1978), ApJ 225, L107. Carvalho et al. (2024), arXiv:2410.16467. NFW halo: Navarro, Frenk & White (1996), ApJ 462, 563. Method: Sterman (2000), Business Dynamics.
This is an independent learning project. It is not affiliated with SPARC, the authors above, or any simulation code.
