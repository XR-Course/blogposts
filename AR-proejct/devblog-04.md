# Devblog #4: Off-Route Detection and Automatic Rerouting

**Project:** AR Campus Navigation Assistant

## Introduction

In the previous devblogs, we covered localization, AR guidance and pathfinding. At this point, the application was already able to calculate
a route and guide the user towards a selected destination.

My focus was to improve the existing navigation system by looking at what happens when the user does not follow the planned 
route.

In a real life scenario, a user might miss a turn, walk in the wrong direction or choose a different hallway. I therefore decided
to implement off-route detection and automatic rerouting, allowing the application to calculate a new route to the same destination.

One of my goals was to reuse the existing functionality instead of implementing a new pathfinding algorithm or making unnecessary changes
to my teammates code.


## Off-Route Detection

I started by creating a seperate class called `OffRouteDetector` in the Navigation module. The idea behind this class was to
seperate the detection logic from the existing navigation service, making it easier to maintain and test independently.

to determine whether the user is off-route, I used vector projection to calculate the shortest distance between the user's current
position and the segments of the planned route.

Since the application is used for indoor navigation, I decided to ignore the Y-axis and only calculate the distance on the XZ-plane.
This prevents the height at which the user holds the phone from affecting the distance calculation.

I introduced a default tolerance of 2 meters. If the user moves beyond this tolerance, the navigation system considers the user to be off-route.

The tolerance can also be adjusted without changing the underlying logic. 

## Automatic Rerouting

For rerouting I reused the existing `IPathfindingService` through constructor dependency injection.

I implemented `TryReroute()`, which calculates a new route from the user's current position to the original destination.
I also added a condition to prevent repeated route calculations while the user remains off-route.

## Android Integration

To make the functionality available on the mobile devices, 
I connected the existing `PathfindingManager` to `DeviceNavigationProvider` in the
Android scene.

This allowed me to extend the existing navigation system without making major changes to the other modules.

## Testing

Before implementing my functionality, I ran the existing 119 tests to establish a baseline.

I then added 14 test cases covering distance calculations, route deviations, automatic rerouting and repeated rerouting.
All 132 tests passed in a regression test run, followed by one additional succesful rerouting test.

I also deployed the application on a Samsung Galaxy S8. The application recognized the marker and displayed the AR navigation
arrows. However, since I had to display the marker on a computer screen instead of printing it, I was unable to fully test navigation
and automatic rerouting in a realistic environment.

## Challenges

During Android deployment, I encountered a build error related to the Unity Pipeline package. Updating the package from version
0.9.0-exp.1 to 0.9.1-expo.1 resolved the issue.

I also encountered an installation conflict, which I solved by temporarily changing the application's package name.

## Reflections and Future Improvements

Working on this project gave me a better understanding of AR tracking, spatial coordinates and how different software modules
can work together.  I also learned the importance of automated testing when introducing new functionality into an existing codebase.

For future improvements, I would focus on handling tracking inaccuracy, improving the rerouting logic and testing different navigation
scenarios in a real campus environment. 





