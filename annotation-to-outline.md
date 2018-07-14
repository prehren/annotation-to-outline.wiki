# What is annotation-to-outline?

annotation-to-outline is a  python program which takes pdf documents annotated in a certain way and automatically generates a structured outline of their contents which can then be typeset using LaTex. It is useful especially when working with academic texts. The program comes with a simple bash script to handle typesetting and shuffling files around.

# Getting started

## Prerequisites

The program was written in Python 3.5. Backwards compatibility has not yet been tested. 
It uses the following third party modules:
* [popplerqt5](https://github.com/wbsoft/python-poppler-qt5)
* [PyQt5](https://www.riverbankcomputing.com/software/pyqt/intro)
* [pylatexenc](https://github.com/phfaist/pylatexenc) 
* [pandas](https://pandas.pydata.org/)

Furthermore, in the bash script, [pdflatex](https://gist.github.com/rain1024/98dd5e2c6c8c28f9ea9d) is used for typesetting.

## Installing

Simply download the project to a location convenient to you. If you want to use run.sh, make sure to make that file executable, by navigating to its location and running
```
chmod u+x run.sh
```
To test whether the program itself is working properly, navigate to the test folder, and then run
```
python ../main.py 'test.pdf' 1 'Summary author test.tex' 'test' 'author' 1 2
```

A LaTex file 'Summary author test.tex' should appear in the test folder (for comparison, see the file 'Summary author test comparison.tex'). To test whether the bash script is doing what it is supposed to do, run
```
. ../run.sh 'test.pdf' 1 'test' 'author' 1 2
```
from the same location. Both a LaTex file 'Summary author test.tex' and a pdf 'Summary author test.pdf' should appear there (for comparison, see the files 'Summary author test comparison.tex' and 'Summary author test comparison.pdf').

# How to Use

The program takes as input pdf documents annotated in a certain way. Documents need to be single column layout. Annotations can probably be done with a number of pdf editors; however, so far, only [Xodo PDF reader](https://www.xodo.com/) has been tested.

Every annotation is made up out of a number of parts:

![](https://github.com/prehren/annotation-to-outline/blob/master/images/annotation.jpg)

In order for the program to work properly, the centre of the textbox containing the type, instructions and title of the annotation needs to be between the upper and lower boundary of the highlighted text.

So far, there are four different types of annotation recognized: definitions, statements, lists and discussion structures made up of questions, objections and answers. Furthermore, there are a number of auxiliary annotation types. All annotation types are illustrated in [this test document](https://github.com/prehren/annotation-to-outline/blob/master/test/test.pdf).

## Auxiliary types

Auxiliary types only have an instructions declared. They may either be used to indicate that a highlighted section continues after a page break or that a highlighted section is continued on the same page after a break. Page breaks are indicated by setting instructions to '...'. Breaks on a page are indicated by setting instructions to ',,,'.

## Definitions

Definitions are declared by setting type to 'D'. They also need to have a title declared, which serves as the definiendum.
 
## Statements

Statements are declared by setting type to 'S'.

## Lists

Lists are declared by setting type to 'L'.

## Discussion structures

Discussion structures can include questions, objections and answers. Questions are declared by setting type to 'Q'. Objections are declared by setting type to 'O'. Answers are declared by setting type to 'A'.


