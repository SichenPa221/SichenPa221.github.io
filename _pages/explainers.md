---
layout: archive
title: "Explainers"
permalink: /explainers/
author_profile: true
---

{% include base_path %}

Interactive pages that explain one idea at a time: a small simulation you can play, pause and scrub, the equations with their live numbers, and short sections of text that jump to the moment that shows each point. I write them when a concept is easier to understand by watching it happen than by reading about it.

[Force Control in One Dimension]({{ base_path }}/explain/force-control-1d/)
------
*Robot control · hybrid force/position control*

A robot presses an earring against a taut string. Isolating the one direction in which force is controlled, the page builds the model from Newton's second law, shows why a PD controller is really a force law (a virtual spring), and compares position control with force control using feed-forward, P and PI terms when the string suddenly gets shorter. The closed-form equilibria are checked against the simulation.

Related post: [From "Making It Work" to "Asking Why It Fails"]({{ base_path }}/posts/2026/11/from-making-it-work-to-asking-why/)

[Hybrid Force/Position Control on a Robot Arm]({{ base_path }}/explain/force-control-2d-arm/)
------
*Robot control · operational-space control · read after the 1D page*

The same polishing task on a planar three-link arm. The page writes out the arm's equation of motion term by term, splits the end-effector motion into a position-controlled direction (along the string) and a force-controlled direction (across it), and shows how the two commands become motor torques through τ = Jᵀf plus gravity, Coriolis and friction compensation. Four controllers (full PI, P only, feed-forward only, position only) run with the same 5 % gravity-model error, so the role of each force-feedback term is visible on its own.
