# Blog #1: The What and Why of XR

Before writing a single line of code this semester, we took a step back and asked two simple questions: what actually is XR, and why would anyone build an app for it instead of a normal phone or desktop app? This post is our answer, and the reason we picked our two projects.

## So many letters

AR, VR, MR, AV, XR. The terms get mixed up all the time. The model that helped us most is the reality-virtuality continuum by Milgram and Kishino from 1994. Picture a line. On the left is the real world exactly as you see it. On the right is a world that is completely computer-generated. Everything else sits somewhere in between.

![Reality-virtuality continuum with our two projects](reality-virtuality-continuum.png)

Virtual Reality lives on the far right: you put on a headset and your surroundings disappear. Augmented Reality is close to the left: you still see the real world, but digital content is added on top. Azuma's classic definition says AR has to combine real and virtual, react in real time and place content correctly in 3D. Augmented Virtuality is the opposite case, a virtual world with a bit of reality in it, like seeing your own hands through passthrough. Mixed Reality covers the whole middle, and XR is the umbrella word for all of it.

Our two projects land on opposite ends of the line. The AR Campus Navigation Assistant shows arrows in a real university corridor, and the VR Fire Safety Training Simulator puts the user inside a virtual office.

## Why not just make an app?

A phone app with a floor plan works fine for most people, so what does XR add?

The biggest difference is where the content lives. On a phone or a laptop everything is trapped inside a flat rectangle. In XR the content is placed in the space around you, and the device tracks your head or phone with six degrees of freedom. You can walk around a virtual object, see it at real size and reach out to grab it.

That is powerful, but it comes at a price. Headsets are heavy and run out of battery. Some people get motion sick. Holding a phone up in front of you gets tiring fast, and typing or reading long text in a headset is no fun at all. So our rule of thumb became: use XR when the task is spatial, dangerous, expensive or needs your hands, and use a normal app for everything else.

Both of our projects try to follow that rule. Reading a 2D floor plan means translating it into left and right turns in your head, which is exactly what the AR arrows are meant to do for you. And a real fire drill with real smoke is something nobody can practise every week, while a virtual one can be repeated as often as needed.

## Feeling like you are there

Two words appear in almost every text about VR: immersion and presence. Slater separates them clearly. Immersion is about the technology: field of view, tracking accuracy, latency, frame rate and audio. Presence is about the person: the feeling of actually being somewhere else. Slater splits it into place illusion, the sense of being in the place, and plausibility illusion, the sense that what happens is really happening.

Presence is fragile. A stuttering frame rate or jittery tracking breaks it instantly. In AR the same thing happens when virtual content drifts away from where it belongs. We have already seen this in our AR project, where pointing the phone at a blank wall made tracking unstable.

## Hands instead of a mouse

Input is where XR feels most different. Instead of moving a cursor, you point with controllers, grab with your hands, look at things or just walk. Teleporting is comfortable but feels less real than walking smoothly, which on the other hand can make people sick. Mobile AR is a mix of both worlds: you move the phone to look around and tap the screen to act, so you constantly have to decide what belongs on the screen and what belongs in the world.

## Where XR is heading

In 1965, Ivan Sutherland imagined the ultimate display, a room where the computer could control matter itself. We are not there yet. Headsets are heavy, AR glasses have a narrow field of view, and the mismatch between where your eyes focus and where they point causes eye strain. Eye tracking, foveated rendering and lighter glasses will help, but for now designing within these limits is part of the job.
