# Design Process
## Introduction
This page documents the design process of the Jenic language.
## The Project
Jenic is written in C++. It uses CMake as a build system to be able to support multiple build systems better and to save time writing clean Makefiles.
The project structure was loosely based on the structure of the LLVM project. It has a lib directory for libraries, and a tools directory for executables. LLVM also uses CMake.
