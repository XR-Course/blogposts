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

![Onboarding interface in Unity](vr-onboarding-ui.png)

*Figure 1: Initial implementation of the VR onboarding interface in Unity.*

I reused components from the XR Interaction Toolkit to implement the exercises.

For the selection exercise, I used an XR Simple Interactable. For the grab and release exercise, I used an XR interactable and its Select Exited event. 

The teleportation exercise was implemented by subscribing to the `locomotionEnded` event from our existing Teleportation Provider. One of my goals was to reuse the existing VR functionality instead of implementing new interaction or locomotion systems.

## User Feedback and Integration

Whenever the user completes an exercise, the instructions and progress indicator are updated automatically. The previous exercise disappears, and the next one becomes available.

This provides immediate visual feedback without requiring the user to manually confirm that an exercise has been completed.

During testing I noticed that the initial placement of the tutorial panel was not ideal. I therefore adjusted its position to make it more visible when entering the VR enviroment.  

![Testing the onboarding interface](vr-onboarding-testing.png)

To integrate the onboarding with the existing scenario flow, I modified the `TrainingGuidance` class.

The original training interface remains hidden during onboarding. Once the tutorial is completed, the onboarding panel
disappears and the original training interface becomes visible.

This allowed me to integrate my functionality without modifying the existing scenario state machine or logic. 

## Testing

I tested the onboarding system using a Meta Quest 3 headset, where I verified the individual exercises and the transition to the actual training interface. Furthermore I implemented six unit tests using NUnit and Unity Test Runner.

The tests cover: 
 - Initial state
 - Valid and invalid state transitions
 - Completion of the tutorial
 - Reset functionality
 - Event notifications

![Onboarding unit test results](vr-onboarding-unit-tests.png)

## Reflection and Next Steps

This part of the project game me a better understanding of how important UI/UX is when developing VR applications.

Even if the functionality works as intended, it does not necessarily mean that the user understands how to interact with it.

By introducing practical exercises and immediate feedback, I aimed to make application more accessible to users with limited VR experience.











