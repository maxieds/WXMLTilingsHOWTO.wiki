# WXML Tilings Programming HOWTO

The purpose of this WXML project is to get users familiar with using [Sage](http://www.sagemath.org/), [SageMathCloud](https://cloud.sagemath.com/), programming in Python, and running commands in a Linux terminal. To do this we will be using the existing source code base for the [WXML Tilings Project](http://www.math.washington.edu/wxml/tilings/) available [here](https://github.com/maxieds/WXMLTilingsHOWTO/archive/master.zip). The best way to get familiar with programming in Python using Sage is by doing, so for the first few weeks we will be performing loose-deadline coding assignments with ``git`` run using the tilings program on the Sage Math Cloud terminal application. 

Full solutions will be provided for a few good example tilings to get users familiar with the source code base for the tilings project and implementing these new tilings. After a few programming HOWTO sessions, the goal of this quarter's WXML project is to get each individual participating in the programming HOWTO to implement their own new tiling from the [Tilings Encyclopedia](http://tilings.math.uni-bielefeld.de/) (see also [here](http://tilings.math.uni-bielefeld.de/substitution/)), which we may then include in the source code and listings on the WXML tilings website. 

# Week 1: Overview, Setting Up Accounts, and Importing Source Code

## Creating a New Tilings Project on the Sage Math Cloud

We should do this step the first week as a group in a computer lab with a projector depending on how many people want to participate. Each individual will need their own account on the [UW SageMathCloud](https://k8s.sagemath.org) and to create a new project called ``WXML Tilings (<YOUR-UNIQUE-NETID>)`` to participate in the HOWTOs described in the next few week's worth of lab meetings below. We are going to have an issue that participants will need upgraded access to the Sage Math Cloud in order to get internet and ``git`` working for their projects. Alternately, students can download a [zip file](https://github.com/maxieds/WXMLTilingsHOWTO/archive/master.zip) of the ``git`` repository, upload it to their cloud account, and then unzip it by running ``unzip master.zip`` from a cloud terminal.

Depending on how many people are going to be participating in the project, it is fine for you to break into small groups to work on each week's HOWTO programming assignment. The important thing is that every member of the group learns enough through working on the assignments so that you will be able to implement a tiling of your own during the last week of the project this quarter. If there is any credit given for the course / project this will be the week that counts, so make sure every group member participates in the assignment and that you try your hardest to solve each week's problem before consulting the provided solutions. Remember that these HOWTOs are supposed to be a learning experience to get you familiar with using Sage and programming in Python with exercises focusing on geometry with tilings, not strict-deadline programming assignments in a usual course on the subject.

## Importing the WXML Tilings Source Code

Open up a new terminal in your project on the Sage Math Cloud and then type the following command: ``git clone https://github.com/maxieds/WXMLTilingsHOWTO.git`` followed by ``cd WXMLTilingsHOWTO``. This puts you in the working directory where we have just imported the WXML tilings source code repository with ``git``. There should now be many Python source files when you type the ``ls -lha`` command at the terminal. You can also browse the Python source files on the web from the repository page [https://github.com/maxieds/WXMLTilingsHOWTO.git](https://github.com/maxieds/WXMLTilingsHOWTO.git). Make sure the working ``WXMLTilingsHOWTO`` directory contains the ``output`` and ``pdfs`` subdirectories by typing ``mkdir -p output pdfs`` or you will receive errors later. We encourage you to edit the source files for each of the HOWTOs in an external text editor outside the cloud such as ``gvim`` (on Windows or Linux) or ``gedit`` (on Linux) and then re-upload your work when you are ready to test it. 

## Review Python Programming References

  - The [source code](http://www.math.washington.edu/wxml/tilings/files/tilings-source.tar.gz) on the WXML tilings website is probably the best reference for the new practice tilings we will be implementing over the next few weeks below. You can browse the individual source files on the repository page [https://github.com/maxieds/WXMLTilingsHOWTO.git](https://github.com/maxieds/WXMLTilingsHOWTO.git).
  - [Python 2 Reference](https://docs.python.org/2/reference/) for Python syntax and the [Python 3 Tutorial](https://docs.python.org/3/tutorial/).
  - Important notes on [programming style](https://en.wikipedia.org/wiki/Programming_style) and a good style [reference](https://www.python.org/dev/peps/pep-0008/) specific to coding in Python. One of the hardest things to get right when programming in a new language is to have consistent and readable style in the code you write. 
  - Python cheat sheets: Make sure to review the quick references [here](http://www.cogsci.rpi.edu/~destem/igd/python_cheat_sheet.pdf) and [here](http://www.astro.up.pt/~sousasag/Python_For_Astronomers/Python_qr.pdf) before the next warm-up assignment.
  - If all else fails, you can try Google and Stack Overflow for answers to your Python hang-ups. However, it is worth noting that just copy-pasting a solution from the web without understanding its contents kind of defeats the purpose of having you work through these programming tutorials to learn Python programming first hand. 

## Introduction to Python Warm-Up Assignment

We are going to do a quick warm-up assignment together to introduce new users to, and remind those with some experience of, the fundamentals of Python. Most of the assignments in the next few weeks will not require all of this machinery, but you are going to need to have a working familiarity with Python variables, assignments, and other basic syntax. Make sure you have reviewed the two brief cheat sheets linked [here](http://www.cogsci.rpi.edu/~destem/igd/python_cheat_sheet.pdf) and [here](http://www.astro.up.pt/~sousasag/Python_For_Astronomers/Python_qr.pdf) before we get started.

**The Assignment:** Create a new file ``WXMLTilingsHOWTO/warmup-assignment/myfibonacci.sage`` which does the following:
  - Defines a new non-recursive function ``Fibonacci`` which computes the nth [Fibonacci number](https://en.wikipedia.org/wiki/Fibonacci_number) using a loop with an array every time the function is called.
  - Print out the first few Fibonacci numbers, ``Fibonacci(n)``, for ``0 ≤ n ≤  11``.
  - The designated format for the output of your program is as follows: 

```
The First Fibonacci Numbers:
   >> Fib( 0) = 0
   >> Fib( 1) = 1
   >> Fib( 2) = 1
   >> Fib( 3) = 2
   >> Fib( 4) = 3
   >> Fib( 5) = 5
   >> Fib( 6) = 8
   >> Fib( 7) = 13
   >> Fib( 8) = 21
   >> Fib( 9) = 34
   >> Fib(10) = 55
   >> Fib(11) = 89
```

Open up a new terminal on the Sage Math Cloud and type ``cd WXMLTilingsHOWTO/warmup-assignment`` followed by ``sage myfibonacci.sage > myfib.out`` to run your program. To see if your program is correct type ``diff myfib.out fibonacci.out``. If there is no output from the ``diff`` command, you have done the warm-up assignment correctly! Once you have verified that your solution is correct, you can compare it to the provided solution file located in the working directory at [``fibonacci.sage``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/warmup-assignment/fibonacci.sage).

# Week 2: Programming HOWTO with the Diamond Triangle Tiling

First, at a terminal on [SageMathCloud](https://cloud.sagemath.com/), type ``cd WXMLTilingsHOWTO`` to return to the working directory we setup last week. We are going to be focusing on the [``DiamondTriangle.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/DiamondTriangle.py) code this week. I have already implemented the first substitution rule in the function ``to_subtiles(self)`` outlined in the image below to get you started. You can check the output directory after issuing the command ``sage -python tiling_pc_plots.py -t DiamondTriangle -i -n 2`` to view the first substitution image at ``output/DiamondTriangle-N.002-tiling.png``.

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/diamond-triangle-rule-with-points.png">
</p>

Recall that the midpoint between two points A and B is given by ½(A + B) and that given a t ∈ [0, 1], a formula for the point t of the straight-line distance between A and B is given by (1-t)•A+t•B. In the diagram, the points ``P1-P19`` then correspond to the following Python variable names in the file: 
  - **P1**: ``t2AC``
  - **P2**: ``midptt2``
  - **P3**: ``t2CB``
  - **P4**: ``pt1BC``
  - **P5**: ``mptBC``
  - **P6**: ``t3CB``
  - **P7**: ``midptt3``
  - **P8**: ``t3BA``
  - **P9**: ``mptAB``
  - **P10**: ``t1AB``
  - **P11**: ``midptt1``
  - **P12**: ``t1AC``
  - **P13**: ``mptAC``
  - **P14**: ``pt1AC``
  - **P15**: ``pt2AC``
  - **P16**: ``trimidpt``
  - **P17**: ``pt1AB``
  - **P18**: ``pt2AB``
  - **P19**: ``pt2BC``

This week's HOWTO programming assignment is to finish coding the coordinates starting after the line ``#### !!!! Fill these coordinates in for the HOWTO !!!! ####`` for the second substitution rule in [``DiamondTriangle.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/DiamondTriangle.py) illustrated below. 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/diamond-triangle-rule-with-points-v2.png">
</p>

To see if you're on the right track you can issue the command ``sage -python tiling_pc_plots.py -t DiamondTriangle -i -n 3`` and refer to the second substitution image located at ``output/DiamondTriangle-N.003-tiling.png``. Once you are confident you have completed the HOWTO programming assignment, you can compare your code with the solution provided in the source code by running ``vim [[https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/DiamondTriangle-Solution.py|DiamondTriangle-Solution.py]]`` followed by ``:x [Enter]`` to exit. 

Finally, to generate the full set of plots in PDF format, run the commands ``chmod +x ./generate-tiling-pdfs.sh`` followed by ``./generate-tiling-pdfs.sh DiamondTriangle 1 4``. When the second command finishes running you can view the plots for pair correlation, angles, angle gaps, slopes, and slope gaps by clicking on the results in the ``pdfs`` folder on the cloud. 

# Week 3: Programming HOWTO with the Tetris Tiling

This week's HOWTO is to implement the first [tetris](http://tilings.math.uni-bielefeld.de/substitution/tetris/) substitution tiling in the [Tilings Encyclopedia](http://tilings.math.uni-bielefeld.de/). The coding this week will be slightly more involved than last week's introduction to Python since it will require you to write your own Python code. Most of the tetris tiling code is already provided for you in [``WXMLTilingsHOWTO/TetrisTiling.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/TetrisTiling.py). For the HOWTO, you will be completing the code in the function ``TetrisTile.to_subtiles`` as you did last week for the [diamond triangle](http://tilings.math.uni-bielefeld.de/substitution/diamond-triangle/) tiling. 

This tiling involves polygonal tiles that have evenly-spaced square vertices with respect to the original tiles. We can perform the substitution rules by geometric formulas involving these points, which we obtain in our Python code by griding and repeated applications of the generalized midpoint formulas from last week. I have filled in the first (square tile) substitution rule shown below to help get you started. 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/tetris-square-rule.png">
</p>

In the ``WXMLTilingsHOWTO`` directory, you can check the output directory after issuing the command ``sage -python tiling_pc_plots.py -t Tetris -i -n 2`` to view the first substitution image at ``output/Tetris-N.002-tiling.png``. The remaining substitution rules you need to fill in in the provided Python source code are given in the next image shown below. 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/tetris-last4-rule.png">
</p>

It may be helpful for you to print out the substitution rule images from the [tetris tiling page](http://tilings.math.uni-bielefeld.de/substitution/tetris/) (or better yet this page) and carefully label the vertex points in your notes for the inevitable debugging later. Keep in mind that it's important to keep consistent labeling on the vertex points and on the reference point vertices in the subtiles since orientations of the original tiles shown above are going to be changing as we perform the substitutions. 

To see if you're on the right track you can issue the command ``sage -python tiling_pc_plots.py -t Tetris -i -n 3`` and refer to the second substitution image located at ``output/Tetris-N.003-tiling.png``. Checking that your line tile substitution rule is correct is going to require running ``sage -python tiling_pc_plots.py -t Tetris -i -n 4`` and examining the corresponding image of the tiling in ''output''. Once you are confident you have completed the HOWTO programming assignment, you can compare your code with the solution provided in the source code by running [``vim TetrisTiling-Solution.py``]([https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/TetrisTiling-Solution.py) followed by ``:x [Enter]`` to exit. To generate the full set of plots in PDF format, run the command ``./generate-tiling-pdfs.sh Tetris 1 5``. 

# Week 4: Programming HOWTO with the Original Danzer 7-Fold Tiling

For the second to last week's HOWTO, we will be focusing on the [Danzer 7-fold original](http://tilings.math.uni-bielefeld.de/substitution/danzers-7-fold-original/) tiling which is located in our local Python form at [``WXMLTilingsHOWTO/Danzer7Fold.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/Danzer7Fold.py). As usual, I have filled in the code for the first substitution rule shown below to get you started. 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/danzer-subst-rules.png">
</p>

The encyclopedia page linked above gives the exact dimensions to which the subtile sides are proportional. Namely, we define the following constants in our Python file: ``sc1 := sin(π/7)``,  ``sc2 := sin(2π/7)``,  and ``sc3 := sin(3π/7)``. Notice that instead of an inflation rule for the substitution tiling, we use a sort of 'deflation rule' where we choose to keep the dimensions of the original tile fixed, and proceed to recurse inwards in the substitution steps by scaling the subtiles by known factors less than one. You will need to fill in the Python source to implement the other two substitution rules this week. [This](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/danzer-hwnotes.jpg) is what my original handwritten notes looked like for the next two substitution cases (it does need some modifications in the ``YELLOW_TILE`` labeling after debugging for a while). 

To see if you're on the right track you can issue the command ``sage -python tiling_pc_plots.py -t Danzer7Fold -i -n 3`` in the ``WXMLTilingsHOWTO`` directory and refer to the second substitution image located at ``output/Danzer7Fold-N.003-tiling.png``. Once you are confident you have completed the HOWTO programming assignment, you can compare your code with the solution provided in the source code by running [``vim Danzer7Fold-Solution.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/Danzer7Fold-Solution.py) followed by ``:x [Enter]`` to exit. As with last week's results, to generate the full set of plots in PDF format, run the command ``./generate-tiling-pdfs.sh Danzer7Fold 1 4``. 

# Week 5: Programming HOWTO with Matrices and Affine Transformations

## The Walton Chair Tiling

Within the tilings [source code](http://www.math.washington.edu/wxml/tilings/files/tilings-source.tar.gz) posted on the WXML webpage, we typically have two types of tiling implementations (at least from the perspective of coding in Python): those using the ``AffineTransformOp`` class (which we cover in the Walton chair and octagonal 1-2-2-5 examples this week) and those using a more geometric approach as in the examples covered in the programming HOWTOs so far. This week we will be focusing on implementing the [Walton chair](http://tilings.math.uni-bielefeld.de/substitution/waltonchair/) tiling by affine transformations. It is intended to be a light week where we enter the corresponding matrix entries in the source code stub located at [``WXMLTilingsHOWTO/WaltonChair.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/WaltonChair.py). These matrices are obtained by composition of the reflection and rotation matrices found [here](http://www.mathplanet.com/education/geometry/transformations/transformation-using-matrices) and [here](https://en.wikipedia.org/wiki/Coordinate_rotations_and_reflections). The next image from the Tilings Encyclopedia shows the two substitution steps. 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/walton-chair-rule.png">
</p>

To see if you're on the right track you can issue the command ``sage -python tiling_pc_plots.py -t WaltonChair -i -n 3`` inside of ``WXMLTilingsHOWTO`` and refer to the second substitution image located in the ``output`` directory. Once you are confident you have completed the HOWTO programming assignment, you can compare your code with the solution provided in the source code by running [``vim WaltonChair-Solution.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/WaltonChair-Solution.py) followed by ``:x [Enter]`` to exit. To generate the full set of plots in PDF format, run the command ``./generate-tiling-pdfs.sh WaltonChair 1 5``. 

## The Octagonal 1-2-2-5 Tiling

The [octagonal 1-2-2-5](http://tilings.math.uni-bielefeld.de/substitution/octagonal-1225/) tiling provides an opportunity to use a [substitution matrix](http://tilings.math.uni-bielefeld.de/glossary/substitution-matrix/) (see also [here](http://tilings.math.uni-bielefeld.de/glossary/substitution/)) which we have not yet employed in the tilings project codebase. We are also going to do a short, straightforward implementation of the tiling this week to complete the programming HOWTOs section of the WXML project. The function you will be finishing is ``self.to_subtiles`` in the file [``WXMLTilingsHOWTO/Octagonal1225.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/Octagonal1225.py). By this point you should be familiar with the debugging / checking-your-code-works process, so we're going to skip these instructions this week. The solution file is located at [``WXMLTilingsHOWTO/Octagonal1225-Solution.py``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/Octagonal1225-Solution.py). The substitution steps are shown in the following image: 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/octagonal1225-rule.png">
</p>

The remainder of this implementation is a mix of the ``AffineTransformOp`` code for the ``WaltonChair.py`` example you just completed and the more geometric-formula-like coding procedure from the first three HOWTOs. That is to say that we're going to be performing affine transformations to generate some of the 'house' tile substitutions and we will be obtaining some of the points by geometric formulas (a mixture of the two methods). I've filled in some of the code in the ``HOUSE_TILE`` case to provide a few transformed 'house' tiles and to show how to obtain the non-transformed vertex points for the 'square' tiles from these transformed subtiles. To generate the full set of plots in PDF format, remember to run the command ``./generate-tiling-pdfs.sh Octagonal1225 1 5``.

Note that the dimensions of the ``SQUARE_TILE`` substitution step and the scaling factors, ``S = 1 + sqrt(2)`` and ``sf := 1 / S = sqrt(2) - 1``, are obtained by considering the square root of the largest eigenvalue of the substitution matrix, ``[ [1, 2], [2, 5] ]``. For another example of this combined method using both affine transformations and geometric formulas for points, see the solution to the [``AmmannA3``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/AmmannA3.py) tiling on the [WXML Tilings](http://www.math.washington.edu/wxml/tilings/) page and its dimensions [here](http://www.math.washington.edu/wxml/tilings/images/AmmannA3-tiling-dimensions.jpg). Basically, the idea is that if you can compute one of the chair tiles geometrically from the previous tiling points, then the remaining chair tiles are generated by rotation, reflection and translation, and the points for the second prototiles are found as vertices of the chair tiles. The whole substitution scheme can of course be done by a purely geometric method, but this type of solution is much more cumbersome than the hybrid method given in the solution linked above. The solution for the [``Sphinx``](https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/Sphinx.py) tiling provides a somewhat different example of an implementation that uses only affine transformations and translations by keeping track of the tiles' orientation at each substitution step to account for reflections across the x and y axes.

# Week 6: WXML Final Project: Implementing a New Tiling in Python

For the final WXML programming project, I want each individual participating to pick out a new (substitution) tiling to implement from the [Tilings Encyclopedia](http://tilings.math.uni-bielefeld.de/substitution/). With permission of the project submitters we may post a few particularly nice examples of the new tilings on our [WXML Tilings Project](http://www.math.washington.edu/wxml/tilings/) page. The dimensions of some tilings from the encyclopedia listings are easier to ascertain, or at least reasonably guess, than others, so figuring out the dimensions for the new tiling you choose to implement is a big first step in the project. Below I have picked out some good, but not too difficult, examples of substitution tilings from the encyclopedia that are a good start for researching the specs for your final projects: 

  * __**Mixed Shape Tilings**__: The [rhomboid triangle](http://tilings.math.uni-bielefeld.de/substitution/rhomboid-triangle/) tiling, the [trapezotriangluar](http://tilings.math.uni-bielefeld.de/substitution/trapezotriangluar/) tiling, and the [Watanabe Ito Soma 8-fold](http://tilings.math.uni-bielefeld.de/substitution/watanabe-ito-soma-8-fold/) tilings, the [rhomb-square octagon](http://tilings.math.uni-bielefeld.de/substitution/rhomb-square-oktagon/) tiling, and the [9-tile sphinx](http://tilings.math.uni-bielefeld.de/substitution/sphinx-9/) tiling (see [our implementation](http://www.math.washington.edu/wxml/tilings/source/Sphinx.py) of the sphinx tiling), the [trapezo-triangular](http://tilings.math.uni-bielefeld.de/substitution/trapezotriangluar/) tiling, the [bowtie-hexagon](http://tilings.math.uni-bielefeld.de/substitution/bowtie-hexagon/) tiling, the [triangle crown](http://tilings.math.uni-bielefeld.de/substitution/triangle-crown/) tiling, [Kenyon's non-FLC](http://tilings.math.uni-bielefeld.de/substitution/kenyons-non-flc/) tiling, and the [Ammann-Beenker rhomb-triangle](http://tilings.math.uni-bielefeld.de/substitution/ammann-beenker-rhomb-triangle/) tiling. The dimensions of the [sphinx](http://tilings.math.uni-bielefeld.de/substitution/sphinx/) tiling are suggested by the following image:

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/sphinx-dimensions.png" width="400">
</p>

  * __**Rep-Tile Substitutions**__:  The [octiamond reptile](http://tilings.math.uni-bielefeld.de/substitution/octiamond-reptile/) tiling, the [quarterhex](http://tilings.math.uni-bielefeld.de/substitution/quarterhex/) tiling (see our implementation of the semi-detached house tiling [here](http://www.math.washington.edu/wxml/tilings/source/SDHouse.py)), the [squiral](http://tilings.math.uni-bielefeld.de/substitution/squiral/) tiling, the [pentiamond AC-2](http://tilings.math.uni-bielefeld.de/substitution/pentiamond-ac-factor-2/) and [AC-3](http://tilings.math.uni-bielefeld.de/substitution/pentiamond-ac-factor-3/) and [AD-2](http://tilings.math.uni-bielefeld.de/substitution/pentiamond-ad-factor-2/) tilings, and the [double half-hex](http://tilings.math.uni-bielefeld.de/substitution/double-halfhex/) tiling. Other examples of rep-tiles that are used to construct substitution tilings include the chair tiling examples given below and the following examples (from the Wikipedia site on [rep-tiles](https://en.wikipedia.org/wiki/Rep-tile)).

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/a_selection_of_rep-tiles.png" width="400">
</p>

  * __**Triangular-Shaped Prototiles**__: 
The [Robinson triangle](http://tilings.math.uni-bielefeld.de/substitution/robinson-triangle/) and an 
[overlapping variant](http://tilings.math.uni-bielefeld.de/substitution/overlapping-robinson-triangle-1/), a somewhat simple [3-1 Tipi](http://tilings.math.uni-bielefeld.de/substitution/tipi-3-1/) triangle tiling for beginners, the 
[viper](http://tilings.math.uni-bielefeld.de/substitution/viper/) tiling, the 
[Chaim's cubic PV](http://tilings.math.uni-bielefeld.de/substitution/chaims-cubic-pv/) tilings, a 
[square-root-6 triangle](http://tilings.math.uni-bielefeld.de/substitution/sqrt6-triangles/) tiling variant, and the 
[Pythagoras 3-1](http://tilings.math.uni-bielefeld.de/substitution/pythagoras-3-1/) and 
[3-2](http://tilings.math.uni-bielefeld.de/substitution/pythagoras-3-2/) tilings.

  * __**Square-Point / Point-Dot Tilings**__: 
The [bat-in-cone](http://tilings.math.uni-bielefeld.de/substitution/bad-in-cone/) tiling, the 
[infinity](http://tilings.math.uni-bielefeld.de/substitution/infinity/) tiling, the 
[open peano](http://tilings.math.uni-bielefeld.de/substitution/open-peano/) tiling, the 
[vampire](http://tilings.math.uni-bielefeld.de/substitution/vampire/) tiling, the 
[pairs-of-squares](http://tilings.math.uni-bielefeld.de/substitution/pairs-of-squares/) tiling, and the 
[bumerang](http://tilings.math.uni-bielefeld.de/substitution/bumerang/) tiling. 


  * __**Tilings with 7-Fold Symmetry**__: The (non-original) [Danzer's 7-fold](http://tilings.math.uni-bielefeld.de/substitution/danzers-7-fold/) tiling and a [variant](http://tilings.math.uni-bielefeld.de/substitution/danzers-7-fold-variant/), and [Maloney's 7-fold](http://tilings.math.uni-bielefeld.de/substitution/maloneys-7-fold/) tiling. A construction of a related 11-fold tiling is given by the [cyclotomic trapezoids](http://tilings.math.uni-bielefeld.de/substitution/cyclotomic-trapezoids-11-fold/) tiling.

  * __**2D Fibonacci Tilings**__: The [Fibonacci times Fibonacci](http://tilings.math.uni-bielefeld.de/substitution/fibonacci-times-fibonacci/) tiling and a [variant](http://tilings.math.uni-bielefeld.de/substitution/fibonacci-times-fibonacci-variant/) of it.

  * __**Pinwheel Tiling Variants**__: The [golden pinwheel](http://tilings.math.uni-bielefeld.de/substitution/golden-pinwheel/), the [non-pinwheel](http://tilings.math.uni-bielefeld.de/substitution/non-pinwheel/), the [10-tile](http://tilings.math.uni-bielefeld.de/substitution/pinwheel-variant-10-tiles/) and [13-tile](http://tilings.math.uni-bielefeld.de/substitution/pinwheel-variant-13-tiles/) pinwheel tiling variants, the [one-half pinwheel](http://tilings.math.uni-bielefeld.de/substitution/pinwheel-1--2/) tiling, the [2-2 pinwheel tiling](http://tilings.math.uni-bielefeld.de/substitution/pinwheel-2-1/), and the [uberpinwheel](http://tilings.math.uni-bielefeld.de/substitution/uberpinwheel/) tiling all make solid examples related to the [pinwheel tiling](http://tilings.math.uni-bielefeld.de/substitution/pinwheel/) we already have implemented [here](http://www.math.washington.edu/wxml/tilings/source/Pinwheel.py) by our open-source tilings program (see also [this](https://en.wikipedia.org/wiki/Pinwheel_tiling) link for hints about dimensions). A subset of these tilings would make good additions to the WXML tilings software webpage. 

  * __**Penrose Tilings**__: We have examples of the 
[Penrose rhomb](http://tilings.math.uni-bielefeld.de/substitution/penrose-rhomb/) and 
[Penrose kite-dart](http://tilings.math.uni-bielefeld.de/substitution/penrose-kite-dart/) tilings explained in the python programming article cited 
[here](http://preshing.com/20110831/penrose-tiling-explained/). Other related tiling examples include the Penrose 
[boat-star](http://tilings.math.uni-bielefeld.de/substitution/penrose-pentagon-boat-star/) tiling and the 
[psychedelic Penrose](http://tilings.math.uni-bielefeld.de/substitution/psychedelic-penrose-variant-1/) tilings, the 
[dite and kart](http://tilings.math.uni-bielefeld.de/substitution/dite-and-kart-2d/) 2D tiling (see also 
[this link](http://mathworld.wolfram.com/PenroseTiles.html) and 
[this link](https://en.wikipedia.org/wiki/Penrose_tiling#Deflation_for_P2_and_P3_tilings) 
for references to other Penrose prototiles).

  * __**Chair Tilings**__: One of the examples of comparing the tiling plots Jayadev and I used in our experimental mathematics article on the tilings project is variants of chair tilings such as the special [Ammann chair](http://tilings.math.uni-bielefeld.de/substitution/ammann-chair/). The next image also suggests some variations of the chair tiling rep-tiles for you to explore in your project. 

<p align="center">
  <img src="https://github.com/maxieds/WXMLTilingsHOWTO/blob/master/wiki-images/chair-reptile.png">
</p>

  * __**Novelty Tilings**__: The [tangram](http://tilings.math.uni-bielefeld.de/substitution/tangram/) (see the [mini-tangram code](http://www.math.washington.edu/wxml/tilings/source/MiniTangram.py)) and the more complicated [tetris](http://tilings.math.uni-bielefeld.de/substitution/tetris-faktor-3/) tiling variant. 

  * __**More Challenging Examples**__: The [Rorschach](http://tilings.math.uni-bielefeld.de/substitution/rorschach/) tiling, the [lord](http://tilings.math.uni-bielefeld.de/substitution/lord/) tiling, the [square-triangle](http://tilings.math.uni-bielefeld.de/substitution/square-triangle/) tiling, the [kite-domino](http://tilings.math.uni-bielefeld.de/substitution/kite-domino/) tiling, and the [canonical 1](http://tilings.math.uni-bielefeld.de/substitution/example-of-canonical-1/) example tiling, among others in the encyclopedia's substitution database. 

## Helpful Hints:

In some cases where the tiling sub-points in the substitution steps are not readily given by nice geometric formulas involving the previous tiling points, you can use the ``Tilings.solve_system`` function to numerically approximate these points (see [Cesi's substitution](http://www.math.washington.edu/wxml/tilings/source/Cesi.py) for an example). 
