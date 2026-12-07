---
layout: single
title: "Setup Unity"
date: 2026-12-07
categories: [labs]
tags: [Unity, VR, XR Interaction Toolkit]
author_profile: true
toc: true
toc_sticky: true
---

## Unity setup

For the first lab, I set up the Unity3D environment on my Mac. I installed Unity Hub, activated the Unity Personal license and created a new project called `IPParis-XR-Lab` using the VR template in Unity 6.6.

The template already included an XR Origin, interactable objects, a teleportation area and a sample environment, so I did not need to configure everything from scratch.

## Testing the VR environment

When I first ran the project in Play Mode, I could see the virtual environment but could not move around. Since I was testing without a physical VR headset, I needed a way to simulate the headset and controller inputs.

The XR Interaction Simulator was already imported in my project (XR Interaction Toolkit 3.6.1), but it was not enabled. I activated it in Project Settings and ran the project again. I was then able to move around using the keyboard and change my viewing direction.

## Bonus: IP Paris customization

To add some IP Paris flavor to the application, I created a 3D text object using TextMeshPro with the following message:

> Welcome to IP Paris  
> XR Lab

I adjusted its position in the scene and tested the result in Play Mode while keeping the original VR template.

![IP Paris welcome text in Unity Play Mode]({{ '/assets/images/unity-setup/ip-paris-customization.png' | relative_url }})

*Figure 1. My customized VR scene running with the XR Interaction Simulator.*

## Reflection

This lab helped me understand how a basic VR project is organized in Unity and how the XR Interaction Simulator can be useful for testing without a headset. I now have a working environment that I can use for the next XR lab exercises.

## Reference

- [Unity Learn](https://learn.unity.com/)
