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
- Progress Updates: 
  - 20240122
    - https://drive.google.com/file/d/1UlXPKfnK5Ft8FnrDMQhCxBzeV9Hl4hAq/view?usp=drive_link
    - TODO
      - Fix the sound problem. Currently, the UE scene cannot play sound at all—no idea what is happening.
      - Change the highlight method from outline to detection box.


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
      - Display "✉️ left vehicle trying to merge" and "⚠️Warning: Red Light" (Not sure if the emoji can be drawn in the scene); at the same time, the voice assistant speaks, "Warning: red light".
    - Keep the speed
- Progress Updates:
  - 20240122
    - https://drive.google.com/file/d/1yXdqO7MQjWCumSVaZvStQmSv7eZQJBxG/view?usp=drive_link
    - TODO
      - Fix the sound problem. Currently, the UE scene cannot play sound at all—no idea what is happening.
      - Change the highlight method from outline to detection box.
