# CNP Generator

The code for this app is written in C++ and doesn't use platform specific features.

You can compile it for any platform, but only the .exe file is included here.

<img width="635" height="400" alt="image" src="https://github.com/user-attachments/assets/e57b0309-7992-492a-bc96-8ed271111081" />


## Overview

This is a terminal C++ app that can generate, read and validate romanian CNP numbers. 

### What are CNPs you might ask?

They are unique identification numbers that every Romanian citizen gets at their birth. Kinda like the social security number in the USA. You can read more about CNP here: [https://ro.wikipedia.org/wiki/Cod_numeric_personal_(Rom%C3%A2nia)](https://ro.wikipedia.org/wiki/Cod_numeric_personal_(Rom%C3%A2nia)). The page is in Romanian, but Google translate is a good friend.

Basically in short: it is built up based on you birth date, birth place and gender.


<img width="1188" height="382" alt="image" src="https://github.com/user-attachments/assets/7ceec0d4-9d4e-4d83-b578-d10afc976ffb" />

<img width="662" height="537" alt="image" src="https://github.com/user-attachments/assets/d9408011-d1b7-4010-bdea-4bf610936a18" />


### Features

- you can generate a CNP based on specific info of a person
- you can generate randomly one or more CNPs at the same time
    - you can then export these into `txt` or `csv` files
- you can check if a CNP is correct, based on its check digit
- you can get data about a person based on their CNP
- you can read about the CNP
- you can view county codes

NOTE: when prompted to enter the name of the county, the input is case sensitive, so you neeed to enter it capitalised, like intead of `brasov` you need to enter `Brasov`.

## How to run

There are two ways:

- Only on Windows: download `cnp_generator.exe` from the release v1.0.0
- The hard way: copy the git, and compile `main.cpp` for your platform. It should work on anything.

## How to use it

You can navigate the app using keys from your keyboard.

On each screen enter the number of the menu you'd like to select (don't enter letters because the app will go into infinite loop).

If you export something, the file will be saved as `export.txt` or `export.csv` in the same folder as the executable.

Please note that both of these files will be generated on launch, regardless of wether or not you chose to export data.
