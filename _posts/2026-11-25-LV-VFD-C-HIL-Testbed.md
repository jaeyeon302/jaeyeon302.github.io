---
layout: post
title: Development of a C-HIL Testbed for a Low-Voltage Variable-Frequency Drive
description: A complete controller-hardware-in-the-loop testbed for control system verification
category: project
published: true
---

This year, I developed a real-time simulation model of a low-voltage variable-frequency drive (VFD) system. The model runs on an RT Box and includes four synchronous generators connected to an LV AC bus, an AC/DC converter, a DC/AC converter, an induction machine, a pre-charge circuit with a diode rectifier, and circuit breakers for each generator and converter.

To test and verify HD Hyundai's commercial control system, I built a controller-hardware-in-the-loop (C-HIL) testbed around this model. With the testbed, we verified not only the control algorithms but also every operating sequence and fault-management scenario, without any modification to the controller source code.

![LV VFD C-HIL test setup](/assets/images/project/lv_vfd_chil_testbed.jpg)

*The LV VFD C-HIL test setup that I built.*

I am grateful to have had this opportunity with my colleagues, Hyeongmin Kim from Seoul National University and Sanghyun Lee from HD KSOE.
