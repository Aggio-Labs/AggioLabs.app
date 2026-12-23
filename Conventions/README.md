# The Conventions of AggioLabs.app

The rules of this repository only, each with its reason. The rules every
repository of Aggio Labs follows are in
<https://github.com/Aggio-Labs/.github/tree/main/conventions>, and are not
repeated here.

## One Page, Without a Build

- The website is what `Site` holds: HTML and CSS written by hand, with no
  framework, no script and no build.
- The French page is `Site/index.html`, the English one `Site/en/index.html`. A
  change of one is made in the other in the same commit.

*Why: a page of three links needs nothing more, and a visitor who changes
language finds the same thing.*

## The Look

- It follows the convention of Web Design. Its bar is neutral, and each card has
  the button of its application in the colour of that application: the one page
  where several colours meet, since no application is open yet.

*Why: a colour says which application one is about to open.*

## What Is Said of an Application

- Only an application that runs in the browser is here. What it does and its
  state come from its own README.

*Why: a promise made here and not kept there misleads the visitor.*
