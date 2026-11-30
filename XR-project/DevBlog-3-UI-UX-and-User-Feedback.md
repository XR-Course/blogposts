# Devblog #3: UI/UX and User Feedback 

**Project:** VR Fire Safety Training Simulator

## Introduction

In the previous devblogs, we covered the environment, hazards, scenario flow and assessment. My focus was to improve the user experience and prepare
the user for the actual fire safety training.

When I first tested our application using a VR headset, I experienced some difficulties understanding the controls and interacting wwith objects in the environment.
This made me consider how someone with no previous VR experience would approach our application.

I therefore decided to implement an interactive onboarding system, allowing the user to learn the basic VR controls before starting the actual training.

## Designing the User Experience 

One of my goals was to reduce the cognitive load for the user. Having to learn the VR controls while identifying hazards and responding
to a fire incident could make training unnecessarily difficult.

Instead of presenting all instructions at once, I divided the onboarding into four steps:

  - Welcome
  - Object Selection
  - Grab and Release
  - Teleportation

The Idea was to let the user learn by performing the actual interactions rather than only reading instructions.

Each step focuses on one interaction, and the user progresses by completing the current exercise.

## Implementing the Onboarding System

I started out by creating a separate folder called `Onboarding` within our existing Interaction module.

Similar to the scenario flow described in the previous devblog, I used a state machine to manage progression of the tutorial. But I wanted o keep the onboarding
logic separate from the actual training logic.

The implementation consists of three main classes:
  - `TutorialManager` - Responsible for managing the current tutorial step and validating state transitions.
  - `TutorialController` - Responsible for connecting the tutorial logic with the VR interactions.
  - `TutorialUI` - Responsible for displaying instructions and updating the progress indicator.

I also implemented an `OnStepChanged` event, allowing the UI and controller to react whenever the user progress to the next step.

This seperation made it possible to test the tutorial logic independently of the Unity scene.

## User Interface and VR Interactions

For the user interface, I created a World Space Canvas using Unity and TextMeshPro. The interface contains a heading,
instructions and a progress indicator.



