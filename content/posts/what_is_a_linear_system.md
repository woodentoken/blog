+++
title = 'What is a linear system?'
date = 2026-12-13T17:53:27-05:00
draft = true
# image = 'cover.jpg'
+++

Linear systems are simplifications of reality, where we make a contract that things stay simple in response to changes.

> What do I mean by simple?

Well, just that changes can be described by lines (and, almost always, just by the slopes of those lines); which are easy to work with. For agreeing to that contract what we get to do in return is use linear algebra.

Specifically, we combine linear algebra with differential equations to arrive at linear dynamical systems, commonly described in "state space form" by

$$\dot{x} = Ax + Bu$$

$x$ is a vector of system state variables.  
$u$ is a vector of control inputs.  
$A$ maps how states affect their own rates of change.  
$B$ maps how control inputs affect the rates of change of the states.

At this point in most linear systems curriculum we now disembark from the island of intuition and arrive on the shores of math curriculum: memorization, vocabulary, and poorly written textbooks and exam questions. It is a tragedy that linear systems are taught this way - what should be firmly intuitive is filtered by a textbook shaped sieve. [Gilbert Strang](https://math.mit.edu/~gs/) taught linear algebra in defiance of this, and [Stephen P. Boyd](https://www.web.stanford.edu/~boyd/) continues this defiance, and releases excellent linear algebra textbooks that stress understanding for free. Following their examples, this post is an attempt to anchor linear systems in intuition.

> How do I keep things intuitive?

Keep things visual! Don't abandon the basics! Seek explanation over memorization!
