---
layout: page
title: System Description
---

Our system is split into three main components: [mapping](./mapping), [gesture recognition](./gesture_recognition), and [navigation](./navigation). For detailed information on each of these components, see the linked pages.

![A flowchart with the overall system architecture](../assets/systemarch.svg)

*The system architecture of our project. Data flows from the ZED camera to the mapping and gesture recognition nodes, which provide information to the navigation node, which provides output to the Neato robot.*