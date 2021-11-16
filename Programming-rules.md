# Project Rules ❗

## General Rules

- We will use `feature-branch`. A new branch is created for each feature and implemented in master via pull request, reviewed by the architect.
- All the code will be properly tabulated and idented.
- All the files have to use the names convencion.
- Every commit will have a pull request before merge.

## Views Rules

- Views will never contain `@php` blade statement or `<?php` html tag 
- All the views will be in blade.
- Don´t use php directcly in yhe view.

## Models Rules

- Models have to be created following arquitecture guidelines.
- Each table will have its dedicated model.
- The attributes in the $ fillable variable must be commented out.
- You must do get and set of each attribute.
- The model name must start with a capital letter.
- The different validation controls are made in the model.

## Routes Rules
- All views will have their route in web.php
- The routes calls in the views will use {{route()}}

## Controllers Rules
- Use individual functions for individual tasks
- Use the corrects calls between views and controllers

## Standards

- The namespace declaration MUST be on the same line as " <? Php "

- The class opening brace MUST go on the same line as the class name.

- Always use PHP's long opening tag <? Php. I did not use the short tag <?.


## Conventions
# A
For the names of the methods: When an object has a main relationship with several 'things', such as objects, parameters, etc ... these names are used:
- set()
- has()
- all()
- get()
- replace()
- remove()
- clear()
- isEmpty()
- add()
- register()
- count()
- keys()

# B

- Use single quotes regularly and double quotes when you want to expand a variable.



