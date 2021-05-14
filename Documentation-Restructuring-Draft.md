ParFlow documentation has become a mess. It is scattered in multiple places and not consistent.
The ParFlow team is looking to cleanup and organize our documentation.

# Rational

The primary concerns for the documentation restructuring:

* Single source / avoid duplication.
* Core documentation should live in repository with source so it is version controlled and easier to maintain.
* Reduce number of locations for documentation.
* Use sustainable technologies.
* Support for getting help into IDE like environments (e.g. PF Key documentation).
* Support for pushing to well-known publication location (e.g. read-the-docs).
* Retain support for PDF/PS publication.

# Documentation Markup Languages

We have selected the following markup languages for user and developer documentation : LaTex, MarkDown (GitHub), Yaml.

Code documentation is in : Doxygen (C/C++) and ?? (Python)

# Publication

Our goal is to have documentation available on read-the-docs.   In addition:

* The user manual and pftools manual will be supplied as PDF files.
* PF keys documentation available in an IDE.

# Documentation Structure

## README.md

This file will contain a brief description and pointers to other sources of information.  The new version of this file will be very minimal.

The current build instructions should be placed in the User Manual.

Location : parflow/README.md
Format : Markdown

## User Manual

This manual is intended to provide introductory/overview material.   The current user manual sections 1, 2, 5 will be in this document.

Location : parflow/docs/manuals/*.tex
Format : Latex

## PFTools Manual

This manual will cover how to use the scripting interface and other supporting utilities for ParFlow.   

The current user manual sections 4 will be in this document.  And what else section 3?

Location : parflow/docs/manuals/*.tex
Format : Latex

## PFKey Reference

The documentation for the PFKey values should be moved to the yaml files in <root>/pf-keys/definitions/* files.  

## ParFlow WIKI

The ParFlow wiki is used for more frequently modified and user contributed documentation.   

### Published Studies

A dynamic list of papers/studies that have used ParFlow.

### Installation Guides

How to build on specific platforms.   General overview and configure documentation goes into the User Manual.   These are step-by-step guides to build on a specific platform.

### FAQ

These are the traditional FAQ type questions/answers.  

Location : GitHub WIKI
Format : Markdown 


## Code Documentation

Code should be documented using Doxygen (C/C++) and ??? for Python.

Future task will be to build this and publish somewhere.   

***

# Open Questions

- [ ] Steve doesn't understand what role splitting the user manual and pftools manual apart is.   
    Not obvious where the sections of the current manual go.   
    
- [ ] What format to use for Published Studies.
    GitHub Wiki supports MarkDown and other options like RST.  Is MD sufficient?

- [ ] Python code comments are in at least two styles.   A SINGLE style needs to be used.

- [ ] Need to figure out what to do about a the software plan and design documents in docs directory.


***

# Tasks

- [ ] The generic configuration/build information from the existing README-*.md files should be moved into User Manual.

- [ ] Existing key documentation needs to be moved from the current Latex User Manual to the yaml files.   The current yaml files are not complete or consistent with the Latex documentation.   Yaml files need review.

- [ ] Move Published Studies to WIKI (section 1.2 of current user manual)

- [ ] Split user manual into user manual and pftools manual

- [ ] Some documentation is buried in the python directory.  This needs to be moved.  E.G. pftools/python/README.md

- [ ] Develop and implement process for processing and pushing docs to read-the-docs
      Should have simple make target to do this

- [ ] ParFlow utilities has a readme.   Needs to be moved to pftools manual.

- [ ] Make sure we have links to the examples from the short courses  
      https://github.com/hydroframe/ParFlow_Short_Course
      https://github.com/hydroframe/ParFlow_Advanced_ShortCourse

