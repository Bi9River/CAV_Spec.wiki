Welcome to the CAV_Spec wiki!



# Scene Specification

[toc]

## Resources

- Speech website: https://ttsmaker.com

## Common Requirements

- The interval between the `information display` and the `hit of the object if no action is taken` is 4 seconds.

## 7 Speed Bump

- Environment: Urban, straight road
- Speed: 25MPH
- Behavior:
  - Highlight the speed bump using the `detection box`; at the same time, the voice assistant speaks, "Speed bump ahead." 
  - Then, the AV keeps its speed and goes past the speed bump.

## 12 Merging

- Environment: Overpass Bridge, near one of the exits.
- Speed: 20MPH
- Behavior
  - Left Car
    - Right turn light enabled
    - Highlight using the `detection box`
    - Finally cut in
  - CV
    - Terminal
      - Display "✉️ left vehicle trying to merge" and "⚠️Warning: Red Light" (Not sure if the emoji can be drawn in the scene), at the same time, the voice assistant speaks, "The left vehicle is trying to merge" and "Warning: red light".
    - Keep the speed
