# Creating a project

To create a project in rasem you can use the following command
```bash
rasem new <project-name>
```

with this you will have your project created.

# Building a project
To make a build of our project it is as simple as making a 
```bash
rasem build
```
this will build the boot.asm, entry.asm, zeroes.asm as well as build your rust project to an assembly which is then compiled by clang.

## Verbose option
To build a project and see the commands that are running you can use
```bash
rasem build -v
rasem build --verboso
```

## Run option
To make a build of your project and have a virtual machine running your os you can use
```bash
rasem build -r
rasem build --run
```