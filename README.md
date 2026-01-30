# Vacuum-World-Agent
This repository contains a warm-up exercise focused on implementing a naive vacuum cleaner agent inspired by the Vacuum World example from Artificial Intelligence: A Modern Approach (AIMA).

This project demonstrates the following course learning outcomes (MLO 6):
Implement the API for a vacuum cleaner agent program
Engage in the exercise workflow used in this course
Apply programming tools to create a naive agent program

File Descriptions

vacuum.py

Contains the implementation of the Vacuum class. This class represents a naive robot vacuum cleaner and exposes the required API used by the test suite.

Methods include:
move_left() – move the vacuum to the left
move_right() – move the vacuum to the right
is_dirty(location) – check whether a given location is dirty
clean(location) – clean the specified location
action(location) – choose an action based on the current location

The implementation is designed to be simple and reactive, passing all tests in test_vacuum.py.

main.py

A scratchpad file for experimenting with the Vacuum class. This file is not graded and exists solely for manual testing and exploration.

vacuum = Vacuum()
print(vacuum)
test_vacuum.py

Contains automated tests that verify the correctness of the Vacuum class implementation. All tests should pass before submission.
