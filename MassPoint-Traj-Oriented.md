# Overview
- Name: FiveTarget-v1
- Category: Classic Control
- Description: MassPoint Goal Oriented

## Instruction Space
- description: 由左到右依序對應各個 target 的 one-hot vector

Name           | Value
---------------|--------------
dimension      | 7
range          | 0 or 1
initialization | random initialization


## Actions
- description: 旋轉

Name           | Value
---------------|-------------- 
dimension      | 1     
range          | [-1, 1]
initialization | N/A

## States Space
- description: x coord, y coord, x facing, y facing

Name           | Value
---------------|--------------
dimension      | 4
range          | [-1, 1] * 4
initialization | [0, -0.5, 0, 1]

## Observation
- description: x coord, y coord, instruction (of 7 dim)

Name           | Value
---------------|--------------
dimension      | 2 + 7
range          | [-1, 1] * 2, [0 or 1] * 5
initialization | initialize to 0

## Goal
- description: checkpoint * 2, target * 5
- coord: 
    - checkpoint: [0, 0.25] and [0, -0.25]
    - final: degree of [18, 54, 90, 126, 162]
- check range: target_size = 0.05

## Max Timestep
- value: 50
