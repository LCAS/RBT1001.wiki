In this part of the workshop you will implement a python program that computes the forward kinematics of a robot and visualises the computed position of the end effector in the 3D space.

## 1. Write the elementary homogeneous transformations matrices

Open the file `week4/scripts/transformations.py` and fill in all the missing symbolic transformations (find the `#TODO` in the code). 

Note that for defining these transformations, we are using the library `sympy` which allows defining symbolic expressions and can perform symbolic computations, also on matrices.

Once you have finished filling all the missing parts, simply executing the script will test that the results obtained by performing various transformations are the ones we expect: `python3 src/week4/scripts/transformations.py`.
Check that all the computed vectors match with the expected values and, if not, fix any error.

## 2. Code the forward kinematics of a 6 DOF robot

Open the file `week4/scripts/forward_kinematics.py` and fill in all the missing symbolic transformations (find the `#TODO` in the code). 

...

## 3. Compare your transformations with the ones from `tf2` 