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

-Models have to be created following arquitecture guidelines.
-Each table will have its dedicated model.

## Routes Rules
- All views will have their route in web.php
- The routes calls in the views will use {{route()}}

## Controllers Rules
- Use individual functions for individual tasks
- Use the corrects calls between views and controllers