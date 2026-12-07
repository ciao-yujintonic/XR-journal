---
layout: single
title: "Perceptual VR"
excerpt: "Exploring human connection through multisensory experiences in VR"
date: 2026-12-07
categories: [lectures]
tags: [Social VR, Haptics, Communication, Perception]
author_profile: true
toc: true
toc_sticky: true
---

*Exploring human connection through multisensory experiences in VR*

## Introduction

One of the reasons why I am interested in XR is its potential to create new ways for people to communicate and connect with each other.
When we communicate in real life, we do not only exchange words. We also experience many other things, such as someone's physical presence, their distance from us, and sometimes physical touch. However, many of these experiences are missing in digital communication.
For this assignment, I selected two papers that explore how different senses can support social interactions in VR.

I wanted to look at them from two different perspectives:

- **Explicit communication:** sharing what we want to say.
- **Implicit communication:** sharing what we experience or feel.

## Paper 1 - VR Whispering

**VR Whispering: A Multisensory Approach for Private Conversations in Social Virtual Reality**

Authors: Xueyang Wang, Kewen Peng, Chonghao Hao, Wendi Yu, Xin Yi, and Hewu Li.
Published in IEEE Transactions on Visualization and Computer Graphics (2025).
[Original paper](https://doi.org/10.1109/TVCG.2025.3549579)

### What is the problem?

Imagine that you are having a conversation with a group of friends, but you want to tell something privately to one person. In real life, you can simply move closer to that person and whisper.
In social VR, however, you might need to send a text message or open a separate voice channel. Even though these methods allow private communication, the experience is quite different from what we do in real life.
The authors wanted to bring the natural experience of whispering into VR.

### How does it work?

![Overview of the Whisper system]({{ '/assets/images/perceptual-vr/whisper-experience.png' | relative_url }})

*Figure 1. Overview of the Whisper system, showing visual, auditory and tactile feedback. Source: Wang et al. (2025), Fig. 1.*

The proposed system, called Whisper, allows users to select another person and speak with their normal voice.
From the receiver's perspective, the sender's avatar comes closer and performs a whispering gesture. The voice is converted into a whisper, and a small fan attached to the VR headset creates airflow near the receiver's ear.
The system combines three sensory modalities:

- **Vision:** Avatar movement, gestures and changes in lighting.
- **Hearing:** Whispering voice and spatial audio.
- **Touch:** Airflow near the ear, simulating another person's breath.

There is also a feature that allows users to check the public conversation they missed while having a private conversation.

### Why use hearing and touch?

When someone whispers to us, we hear not only their words but also the particular sound of their voice. We can sometimes feel their breath and understand how close they are to us.
I find the use of airflow particularly interesting because it does not really provide additional information about the message itself. Instead, it changes how we experience the message and the presence of the other person.
The combination of these senses makes the interaction feel more personal and natural.

### Main findings

After an initial study with 20 participants, the researchers conducted another study with 24 participants to compare Whisper with text messaging and private voice channels.
Whisper showed improvements in several aspects, including:

- Perceived privacy
- Intimacy
- Distinction between public and private conversations
- Perceptual realism
- Social presence

17 out of 24 participants preferred Whisper over the other methods.

![Participant preference for Whisper]({{ '/assets/images/perceptual-vr/whisper-results.png' | relative_url }})

*Figure 2. Participant preference for Whisper (17 out of 24 participants). Visualization based on Wang et al. (2025), Section 5.6.*

However, some participants experienced difficulties understanding the converted voice, and some initially felt uncomfortable with the airflow or the avatar suddenly approaching them.
I think the main contribution of this paper is that it brings back some of the social cues that are lost in digital communication, rather than just providing another way to exchange messages.

## Paper 2 - I Feel You

**I Feel You: Impact of Shared Body Sensations on Social Interactions in Virtual Reality**

Authors: Yujie Tao, Jordan Egelman, and Jeremy N. Bailenson.
Published at IEEE ISMAR (2024).
[Original paper](https://doi.org/10.1109/ISMAR62088.2024.00126)

### What is the problem?

We can share our voices, facial expressions and movements through digital technologies. But what about our physical sensations?
For example, when we see someone being touched on their arm, we can observe the interaction, but we cannot normally experience the same physical sensation.
This paper investigates whether sharing such bodily sensations can change how we perceive and connect with others.

### How does it work?

![Shared body sensations in social VR]({{ '/assets/images/perceptual-vr/shared-touch-experience.png' | relative_url }})

*Figure 3. Examples of shared tactile sensations between a virtual agent and a participant. Source: Tao et al. (2024), Fig. 1.*

In the experiment, participants observed a conversation between two virtual agents.
Whenever one of the agents experienced touch, the participant received corresponding tactile feedback on their own body.

For example:

- When the agent was touched on the forearm, the participant felt a vibration on their forearm.
- When the agent touched someone with their hand, the participant felt a vibration on their palm.
- When the agent pressed their hands together, the participant received feedback on both hands.

The researchers used VR controllers and haptic armbands to provide these sensations.

### Why use touch?

The research was inspired by mirror-touch synesthesia, a phenomenon where some people physically experience a sensation when they see another person being touched.
By synchronizing what the participant sees with what they physically feel, the researchers wanted to create a sense of shared bodily experience.
Instead of simply observing another person's interaction, the participant can physically experience part of it.
What interests me here is that touch becomes a way to connect with another individual, even without directly interacting with them.

### Main findings

The study involved 32 participants. Each participant observed two conversations and shared tactile sensations with one of the virtual agents in each conversation.
The results showed that participants:

- Experienced a stronger body illusion towards the agent they shared touch with.
- Reported greater interpersonal closeness, which the authors used as a measure of empathy.
- Moved closer to that agent after the conversation.

![Effects of shared tactile sensations]({{ '/assets/images/perceptual-vr/shared-touch-results.png' | relative_url }})

*Figure 4. Effects of shared touch on body illusion, interpersonal closeness and minimum interpersonal distance. Visualization based on Tao et al. (2024), Section 4.*

Interestingly, sharing touch did not significantly increase social attraction or attention towards the agent.
One limitation is that participants were observing pre-recorded conversations between virtual agents. We still do not know whether the same effects would happen during spontaneous conversations between real users.
The main contribution of this paper is the introduction of a new form of social interaction that goes beyond what is normally possible in physical reality.

## Discussion - Sharing Messages vs. Sharing Experiences

![Explicit and implicit communication in VR]({{ '/assets/images/perceptual-vr/comparison.png' | relative_url }})

*Figure 5. Two approaches to human connection through multisensory experiences in VR. Conceptual comparison based on Wang et al. (2025) and Tao et al. (2024).*

Although both papers use tactile feedback, they use it for different purposes.

|                   | VR Whispering         | I Feel You                |
| ----------------- | --------------------- | ------------------------- |
| Communication     | Explicit              | Implicit                  |
| Non-visual senses | Hearing and touch     | Touch                     |
| Shared content    | A private message     | A bodily sensation        |
| Main purpose      | Privacy and intimacy  | Empathy and connectedness |
| Approach          | Restoring social cues | Augmenting social cues    |

In VR Whispering, touch supports the delivery of an intentional message. In I Feel You, touch itself becomes a medium for sharing an experience.
The first paper tries to recreate something that already exists in real life, while the second paper explores an experience that is not normally possible.
I think this is an interesting difference. VR does not necessarily have to imitate reality. It can also allow us to experience and share things in new ways.

## Personal Reflection

Before looking at these papers, I mostly thought about additional sensory feedback as a way to make VR more immersive and realistic.
However, these two studies made me think more about the social role of our senses. Sensory feedback can also influence how we perceive another person's presence and how close we feel to them.
At the same time, feeling closer to someone does not necessarily mean that we understand them better. I think this is something important to consider, especially when designing technologies for empathy and human connection.

Another question is how much control users should have over these experiences. For example, would I always want to feel what another person feels? Would I be comfortable with someone virtually entering my personal space without asking?

These questions lead me to think about a possible direction for future XR research:

**How can we design multisensory virtual environments that help people connect and understand each other while respecting their personal boundaries?**
