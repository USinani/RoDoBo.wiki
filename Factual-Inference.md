# Factual inference for an industrial robot

A robot could be considered as a system able to adapt its setup for operating in different environments while being able to take input, combine it, process and output an action in accordance to its defined goal.

What is meant by inference?

Imagine an event space of total three colors
Red, Green, Orange = result space
assign an action to each color:
Red - Do not take action/move
Orange - Move conditionally (i.e move for 1s/1m/1step/1time/ etc )
Green - Free to move 

In this imaginary example, we defined the input and the output for the robot to be able to operate based on these rules. Now the question becomes how can a machine infer without knowing/understanding these definitions but only observing?

From a probabilistic perspective it can calculate, and find out what could have been the situation presented to the system/machine/robot.

