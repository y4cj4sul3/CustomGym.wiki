# Overview
- Name: ReacherGoal-v0
- Category: Mujoco
- Description: Reacher Goal Oriented

## Instruction Space
Name           | Value
---------------|--------------
description    | final target(5, dim one-hot)
dimension      | 5    
range          | one-hot vector
initialization | random initialize: task-id


## Actions
Name           | Value
---------------|--------------
description    | mujoco 內定的     
dimension      | 2     
range          | `[[-1, 1], [-1, 1]`]
initialization | N/A

## States Space
Name           | Value
---------------|--------------
description    |
dimension      |      
range          | 
initialization | 幫我把qpos和qvel印出來(尤其是qpos[2:4]) 在reset_model時

## Observation
Name           | Value
---------------|--------------
description    | description: agent coord(2), 角速度(2)
agent coord    | 原本是[-.21, .21] 做過normalize後變[-1, 1]
dimension      | 4
range          | [[-1, 1]*2, [-inf, inf]*2]
initialization | all 0

## Goal
Name           | Value
---------------|--------------
description    | checkpoint2, target5
coord          | 
check range    | 0.019

## Max Timestep
  - value: 15