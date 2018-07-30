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

A LaTex file 'Summary author test.tex' should be created in the test folder ([this file](https://github.com/prehren/annotation-to-outline/blob/master/test/Summary%20author%20test%20comparison.tex)). To test whether the bash script is doing what it is supposed to do, run
```
. ../run.sh 'test.pdf' 1 'test' 'author' 1 2
```
from the same location. Both a LaTex file 'Summary author test.tex' ([this file](https://github.com/prehren/annotation-to-outline/blob/master/test/Summary%20author%20test%20comparison.tex)) and a pdf 'Summary author test.pdf' ([this file](https://github.com/prehren/annotation-to-outline/blob/master/test/Summary%20author%20test%20comparison.pdf)) should be created there.

# How to Use

## Annotating documents

The program takes as input pdf documents annotated in a certain way. Documents need to be single column layout. Annotations can probably be done with a number of pdf editors; however, so far, only [Xodo PDF reader](https://www.xodo.com/) has been tested.

Every annotation is made up out of a number of parts:

![](https://github.com/prehren/annotation-to-outline/blob/master/images/annotation.jpg)

In order for the program to work properly, the centre of the textbox containing the type, instructions and title of the annotation needs to be between the upper and lower boundary of the highlighted text.

So far, there are four different types of annotation recognized: definitions, statements, lists and discussion structures made up of questions, objections and answers. Furthermore, there are a number of auxiliary annotation types. All annotation types are illustrated in [this test document](https://github.com/prehren/annotation-to-outline/blob/master/test/test.pdf). What the program does with them is illustrated in [this document](https://github.com/prehren/annotation-to-outline/blob/master/test/Summary%20author%20test%20comparison.tex) (LaTeX) and [this document](https://github.com/prehren/annotation-to-outline/blob/master/test/Summary%20author%20test%20comparison.pdf) (finished pdf).

### Auxiliary types

Auxiliary types only have an instructions declared. They may either be used to indicate that a highlighted section continues after a page break or that a highlighted section is continued on the same page after a break. Page breaks are indicated by setting instructions to '...'. Breaks on a page are indicated by setting instructions to ',,,'.

### Definitions

Definitions are declared by setting type to 'D'. They also need to have a title declared, which serves as the definiendum.
 
### Statements

Statements are declared by setting type to 'S'. Title is optional for statements. 

'-' may be declared in the instructions. This results in an arrow being set before the statement. 

### Lists

Lists are made up of two parts: The list title and the list items.

List titles are declared by setting type to 'L'. They are the only annotation objects which do not have any highlighted text. This means that they cannot be placed in such a way that they are the closest textbox to the upper boundary of a given section of highlighted text. Title is optional for list titles.

List items are child annotations to a given parent list title annotation. They are declared in the following way: If the corresponding list title has title declared, for the n-th list item, set title to xn, where x is the first letter of list title. If list title has no title declared, for the n-th list item, set title to 'in'. In every other respect, list items function like statements. For the last list item in a given list, '.' needs to be declared in the instructions.

Nested lists are possible.

### Discussion structures

Discussion structures can include questions, objections and answers. Questions are declared by setting type to 'Q' or 'Qn'. Objections are declared by setting type to 'O' or 'On'. Answers are declared by setting type to 'A' or 'An'. In all cases, n is a natural number. '-' may be declared in the instructions.

Every discussion structure is initiated by some parent objection, question or answer. Say the parent's type is 'X'. This parent annotation can then have child objections, questions or answers. This is done declaring '(X)' in the child annotations instructions. Child annotations need to be numbered consecutively. So, for instance, for the n-th answer, type needs to be set to 'An'. Every child objection, question or answer can in turn become a parent.

## Running the program

Navigate to the folder where the annotated pdf you wish to create a structured outline out of is located. Then do the following:

### run.sh

Simply run from command line without any arguments like so
```
. PATH_TO_FILE/run.sh
```
where PATH_TO_FILE is the path to run.sh on your machine. Instructions on what arguments to supply will be displayed.

### main.py

Run from command line
```
python PATH_TO_FILE/main.py [1] [2] [3] [4] [5] [6] [7]
```
with the following arguments: 
[1] input file name;
[2] page number of the first page to be extracted from as numbered in the input file;
[3] output file name;
[4] title of the input document;
[5] author of the input document;
[6] number of the first page to be extracted from;
[7] number of the last page to be extracted from.




