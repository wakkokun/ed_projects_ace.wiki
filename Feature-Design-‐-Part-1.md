This document will dive into original problem definition, design brainstorm, functional feature definition.

**[NOTE] This is featured on the wiki's home page due to it's importance for optimal and long term design.**

# 1. Original Problem Definition
First, every existing software solves a problem, even if the problem sounds absurd or at first sight seems like a nonsense.

Let's clarify the misconception about "video-games do not solve any problem" or "someone did a useless or *silly* software that doesn't solve any problem".

Both scenarios solve a problem, but people see they don't because they're not the ones have the problem. Video-games (in general) solve the need for entertainment, useless/*silly* software solves niche issues or serve as entertainment/practice for the developer if they are done to be useless/*silly* on purpose.

# 2. Design Brainstorm
Now that we clarified that all software solves issues, not matter what, I will explain which basic design concepts are ideal to brainstorm before functional feature definition.

## 2.1. Target User
Knowing which is the problem we are trying to solve, we have to know what is the kind of user will use our project. Try to think what kind of person has this problem (A web developer, tech support, streamer, etc...).

## 2.2. User Necessities
Once target user is defined, we have to know what needs the user and what doesn't need. For example, if we're designing an app for streaming, the target user will need support for most of the live streaming platforms and the ability to add new platforms if they're not supported out of the box. A web developer rarely needs this.

## 2.3. Exploring Necessities
Listing user needs might seem like it's all we have to do, until you find out *you are not the person making the wish-list for Santa Claus, you are the elf/elves working on the product for all these people that need a solution*. This means we have to understand which are the requirements to take for granted every single need of the average user. Returning to the example of the live streamer, we know they need to be able to stream on any platform of their preference, but we didn't think *"how?"*. A live streaming application will need to capture video and audio from one or various sources, compatibility for video and audio codecs, live streaming protocols, platform authentication and so on.

# 3. Functional Feature Definition
We know what the user really needs, but we didn't really specified how this translates to the application. Now, I explain how can you define the functional features.

Our live streaming software needs a way to communicate with the user, let's find a way to make it easy and fast for the target type user.

The target type of user has a low-end/low-power mobile device and will comfortably use the terminal if avoids the need to buy a new or more powerful device. A Terminal User Interface is both a low friction, high efficiency solution for this type of user!

Target user device will have MS Windows, GNU/Linux or FreeBSD, let's add support for H264 and AAC with both open source software and hardware encoding options, and use a cross-platform framework like GStreamer for capturing both video and sound.

*"Target user needs `A`, let's add `B` to satisfy that need"* is the concept/philosophy I'm communicating as the generic strategy for software developing.