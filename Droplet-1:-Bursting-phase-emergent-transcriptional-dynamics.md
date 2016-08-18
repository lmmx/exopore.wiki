<sup>`TODO:rename`</sup>

- Part 1 of 2: see [[Droplet 2: Dielectric effects and ultrafast local water induced currents on DNA]]

As the title of this piece suggests, there's quite a lot to discuss here, so I'll be splitting this up into two parts. First off, in this post I'm going to describe hydration dynamics in biology, and then after touching on water structure and giving some further reading, I'll go into some _incredibly cool_ biophysics, on the spark of life that runs through the (slightly glassy, not quite watery) water inside cells. How that water is structured through _macromolecular crowding_, which in turn is modulated through the processes of transcription and translation which you could be mistaken for thinking are reliable, predictable workhorses steadily building up cellular infrastructure.

__Not so fast!__

As pointed out in [[Barabasi: Bursts]] (his 2005 book, and discussed in [a letter to Nature](http://www.nature.com/nature/journal/v435/n7039/abs/nature03459.html)), transcription is coupled to things like the bioenergetic pathway that releases the pressure of dangerous intermediates in oxidative phosphorylation (from core metabolism and energy production) into nice, friendly forms, things which can get lumped happily behind a membrane and stay there without bumping all over the place and setting off little explosions with everything they touch.

- `TODO:finish this transition`
- `TODO:go back and read Barabasi's letter to Nature`

---

- phase-emergence, of protein structure/conformational entropy + transcriptional dynamics themselves, explored through dielectrics, water structure (some of which are non-osmolar)

- ![](https://raw.githubusercontent.com/lmmx/shots/30fa893b9cc7f666f30fde50cef0c3a9d8669fab/2016/Aug/roadblocks-macromol-crowding-polymerase-self-org.png)
- me: I knew protein [conformational entropy](https://en.wikipedia.org/wiki/Conformational_entropy) transduced [phase state](https://en.wikipedia.org/wiki/Phase_(matter)) but not regulation of gene expression! So change in dielectric and water structure 
  - ![](https://raw.githubusercontent.com/lmmx/shots/30fa893b9cc7f666f30fde50cef0c3a9d8669fab/2016/Aug/roadblocks-macromol-crowding-polymerase-self-org-connect.png)

 dielectric:water structure coupling

> During transcription, RNA polymerase competes for space on the DNA with other DNA binding proteins and higher order DNA structures acting as roadblocks. Though it is known that individual polymerases often slow down when forcing roadblocks, the effect of crowding on transcription as a whole is not clear. Based on quantitative theoretical modeling, we show that interactions with roadblocks induce a strong kinetic attraction between polymerases, causing them to self-organize into pelotons. Peloton formation explains observed nucleosome and polymerase density profiles close to the initiation site on highly transcribed genes, and how these densities depend on induction levels. At termination, pelotons translate into transcriptional bursts that dispaly the same characteristics as those observed in vivo. Our model thus unifies common spatial and temporal transcription patterns as arising from a non-specific interaction between roadblocks and polymerases. The generality of our model suggests that peloton formation might be ubiquitous in systems where molecular motors interact with dynamic roadblocks.

While I'm on the subject: see also,

- Torsten Siebert et al. (2016) [Range, Magnitude, and Ultrafast Dynamics of Electric Fields at the Hydrated DNA Surface](http://dx.doi.org/10.1021/acs.jpclett.6b01369), _The Journal of Physical Chemistry Letters_. 
  - paper I came across via @eka-mark's Tumblr the other day, after I'd shared a Phys.org post he'd dug out of my _naïve locus_ reading archive:
   "[Ultrastrong, ultrafast and local—water induces electric fields at the surface of DNA](http://phys.org/news/2016-08-ultrastrong-ultrafast-localwater-electric-fields.html)" ([via _naivelocus_](http://naivelocus.com/post/148447584086/ultrastrong-ultrafast-and-localwater-induces))
  - ![](https://raw.githubusercontent.com/lmmx/shots/master/2016/Aug/metacognition-lol-naive-locus-ultrastrong-ultrafast-local-water-induces-electric-fields-on-dna.png)

- ...coincidentally a few days after he [posted](http://eka-mark.tumblr.com/post/147807660266/here-are-some-nice-pictures-of-small-water) a fantastic diagram from a review of water H-bond network structures

  ![](https://raw.githubusercontent.com/lmmx/shots/8736141e3c1d04bef40aa6a8d99816a3435ba946/2016/Jul/kenta-mizuse-thesis.png.png)
 
  > Here are some nice pictures of small water clusters from Kenta Mizuse’s thesis, _Spectroscopic Investigations of Hydrogen Bond Network Structures in Water Clusters_.

  > Notice that n=6 is the minimum number of water molecules necessary for a 3D structure, and for one with 3 nearest neighbors (in clusters for n<6 each molecule has just 2 neighbors). Water molecules typically prefer to have 4 nearest neighbors (just like carbon and silicon!), but higher coordination numbers are possible.

  > As n gets bigger, the variety of possible cluster geometries grows (one might even say explodes) combinatorially. I will probably post more pictures from this book as I read it."

## That's neat and all but what's it got to do with biochemistry?

A good question, which I did ask in the back of my head even as I appreciated them.

If you're a biochemist however, water should always be on your mind - it's what our cells sit in, in some form or another.

As I've discussed in prior posts, water arranges itself in a 'hydration layer' around proteins, and as mentioned above it forms an electrically active one around DNA! To read about the protein hydration layer (which is really the most exciting part of the protein in many respects), check out:

- on [haemoglobin and its structural dynamics](http://biochemistri.es/about-time), diving down into the main paper's references until I reached water:

  > Hydration plays a fascinating role in protein dynamics… Recent accounts report that the hydration layer is coupled to protein motions, like a ‘skin’ mediating the large-amplitude motions required for biological activity.

- on [the glycocalyx](http://biochemistri.es/post/53349228770/the-layer-of-carbohydrate-covering-cell-surfaces), "the layer of carbohydrate covering cell surfaces," the orientations of lead sugars to 'communicate' through induced water structuring(!)

- on [AQP0, aquaporin 0](http://biochemistri.es/post/60583901564/the-protein-that-maintains-the-clarity-of-the-lens), `TODO:finish`


- a mega post on many levels — definitely one of the essays I'm proudest of on here — [_The Wet IDP_](http://biochemistri.es/the-wet-idp) (that's [_intrinsically disordered protein_](http://en.wikipedia.org/wiki/Intrinsically_disordered_proteins) to the uninitiated), in which I wandered deep into the goings on at _D. E. Shaw_ research labs, a private U.S. firm doing world-renowned computational chemistry (the first private group I'd seen outside pharma and drug development).  
  
  They use a supercomputer to simulate the hydration layer over these highly unpredictable protein surfaces, to peer at the fundamental models we hold about the form of biological entities (down to the very _vibration_ of their atoms).

- Lastly I couldn't give a list of water-related references without [this essay on “_Life at low Reynold's number_”](http://biochemistri.es/enzymes-at-low-re). Reynold's number (Re) is a biophysical constant developed by E. M. Purcell, and presented at Harvard in 1976.

  Put simply, it tells us about the ratio (or 'scaling') between forces of inertia and viscosity in discussions of fluid mechanics (applicable to everything from oil in underground pipes to blood in our vessels, as well as air (also a 'fluid') with birds and all manner of winged bugs.

  - As mentioned in the midst of the essay, I posted the MIT course notes up with all diagrams and an adjustable font size switch [here](http://biochemistri.es/life-at-low-reynolds-number) for your enjoyment, and in case you'd prefer to read the original work before my review.

- - -

`TODO:triage`

- Hancock and Jeon (2013) [New Models of the Cell Nucleus: Crowding, Entropic Forces, Phase Separation](https://books.google.co.uk/books?id=8eq-AQAAQBAJ&pg=PA208&lpg=PA208&dq=transcriptional+burst+%22dielectric%22&source=bl&ots=HVjBxSS4KS&sig=I5f3whb2Lhn8vBB62DJBEf_iHhk&hl=en&sa=X&ved=0ahUKEwiO3P2hosvOAhUmCcAKHWfOCOIQ6AEIHDAA#v=onepage&q=transcriptional%20burst%20%22dielectric%22&f=false)

  ![](https://raw.githubusercontent.com/lmmx/shots/afc66095f35e2952a5d21115a028141396e63515/2016/Aug/hancock-2013-new-models-of-the-cell-nucleus-entropic-forces-phase-sep-and-fractals.png)

  - (NB have access to this book as PDF, downloaded on laptop)

- [Crowding-induced transcriptional bursts dictate nucleosome and polymerase density profiles along genes](http://biorxiv.org/content/early/2016/08/18/065268), doi:[10.1101/065268](http://dx.doi.org/10.1101/065268)

  > During transcription, RNA polymerase competes for space on the DNA with other DNA binding proteins and higher order DNA structures acting as roadblocks. Though it is known that individual polymerases often slow down when forcing roadblocks, the effect of crowding on transcription as a whole is not clear. Based on quantitative theoretical modeling, we show that interactions with roadblocks induce a strong kinetic attraction between polymerases, causing them to self-organize into pelotons. Peloton formation explains observed nucleosome and polymerase density profiles close to the initiation site on highly transcribed genes, and how these densities depend on induction levels. At termination, pelotons translate into transcriptional bursts that dispaly the same characteristics as those observed in vivo. Our model thus unifies common spatial and temporal transcription patterns as arising from a non-specific interaction between roadblocks and polymerases. The generality of our model suggests that peloton formation might be ubiquitous in systems where molecular motors interact with dynamic roadblocks.

  - _BioRxiv_, Aafke A van den Berg, Martin Depken on August 18, 2016.