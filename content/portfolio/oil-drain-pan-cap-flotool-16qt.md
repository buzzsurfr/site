---
title: "Oil Drain Pan Cap - FloTool 16qt"
date: 2026-12-18T09:05:00-05:00
draft: false
categories: ["3D Printing"]
project_type: "design and make"
status: "finished"
description: "A replacement cap for a FloTool 16 qt oil drain pan, with a round fluted knob you can turn with oily hands and an inlaid TPU gasket."
image: "/images/uploads/oil-drain-pan-cap-flotool-16qt-1.jpg"
gallery:
  - "/images/uploads/oil-drain-pan-cap-flotool-16qt-1.jpg"
tags: ["3D Printing", "Hardware"]
platform_links:
  - platform: "makerworld"
    url: "https://makerworld.com/en/models/3848707-oil-drain-pan-cap-flotool-16qt"
original_design_url: "https://makerworld.com/en/models/2244414"
original_designer: "b_wolf2003"
---

My FloTool 16 quart oil drain pan (part 42003MI) was missing its cap. There's an existing model of the plug with the thread dimensions, but its square head is miserable to turn with oily hands. I kept the thread from that model and gave it a round knob with ten rounded finger grooves instead.

## The Process

I modeled the new knob in Fusion around the original thread, which I measured from the mesh: roughly 52 mm outside diameter and a pitch of about 2.4 to 2.5 mm. The knob sits on the bed with the threads pointing up, so it prints without supports.

A 2 mm gasket (60 mm OD, 54 mm ID) is inlaid 1 mm into the underside of the knob. It's a separate solid in the 3MF, so the slicer treats it as its own object and it can go in a different filament. The knob is printed in ASA and the gasket in Bambu TPU for AMS, for a 1.3 hour print with about 22 g of ASA and 2 g of TPU.

## Result

It gives you something to hold, and the gasket seals the cap against the pan. I'd use ASA or ABS rather than PLA, since PLA softens in a hot garage and creeps under hand-tightening torque. The thread comes straight from the original model with no clearance added by me, so print a short thread-only test ring in your filament first. I picked the gasket diameter before I knew the pan's rim size, so check it against yours.

## Files & Links

- [Download on Makerworld](https://makerworld.com/en/models/3848707-oil-drain-pan-cap-flotool-16qt)
- [Original plug by b_wolf2003](https://makerworld.com/en/models/2244414), used as the thread reference
