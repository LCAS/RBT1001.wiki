### Move TAIGo's arm joints:
publish on the topic `/arm_controller/safe_command`.
Example:
```bash
header: 
  seq: 5
  stamp: 
    secs: 0
    nsecs:         0
  frame_id: ''
joint_names: 
  - arm_1_joint
  - arm_2_joint
  - arm_3_joint
  - arm_4_joint
  - arm_5_joint
  - arm_6_joint
  - arm_7_joint
points: 
  - 
    positions: [1.1435, -0.389, 0.0004, 0.0003, -0.0001, 0.0, 0.0]
    velocities: []
    accelerations: []
    effort: []
    time_from_start: 
      secs: 1
      nsecs:         0
```

I think that this assumes that the command is always safe, hence doesn't check  for collisions.