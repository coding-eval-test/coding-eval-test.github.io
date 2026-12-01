---
id: python-idioms-drills
title: "Python Idioms: Decorators, Generators & Files"
summary: >-
  Five short, independent problems on decorators, generators, context managers,
  reading and writing files, and classes that write their own repeated parts.
  Each hands you a small piece of working code and a list of requirements, the
  way a timed coding evaluation does.
difficulty: intermediate
track: python
format: problem-set
estimatedMinutes: 90
stack:
  - Python 3.11
  - pytest
objectives:
  - Wrap any function with reusable behaviour without changing how it is called
  - Process a stream one item at a time instead of loading it whole
  - Guarantee cleanup with a with block, even when the work fails
  - Read and write text files that behave the same on every machine
  - Move repeated class code into building blocks that run when a class is defined
prerequisites:
  - Python functions, classes and exceptions
  - Recommended first — the Python OOP & Exceptions problem set
  - A GitHub account
templateRepoUrl: https://github.com/coding-eval-test/scenario-python-idioms-drills
workItems:
  - id: P1
    type: problem
    title: Decorators
    points: 20
  - id: P2
    type: problem
    title: Generators
    points: 20
  - id: P3
    type: problem
    title: Context managers
    points: 20
  - id: P4
    type: problem
    title: File I/O
    points: 20
  - id: P5
    type: problem
    title: Metaprogramming
    points: 20
published: false
order: 2
---

## What this is

Not a scenario. There is no backlog and no single codebase to learn — there are
five separate problems, each fifteen to twenty minutes long, each in its own
folder with its own statement, starter code and tests. It rehearses the kind of
evaluation that hands you a small project and a short list of requirements and
scores how many test cases you get through. It picks up where the Python OOP &
Exceptions set stops.

## What you get

For every problem: a few dozen lines of code that already work, a statement
listing what to build against them, and two test files — one for the
requirements, one for the behaviour that must keep working. Do the problems in
any order.

## How you are assessed

Every push runs the grading workflow and writes a scorecard. Each problem is
worth 20 points and earns partial credit, rounded down: pass eight of P1's ten
tests and you earn 16 of its 20 points. Breaking behaviour that already worked
halves what that one problem earns — it never touches the others. The tests are
counted, so removing, adding or skipping one scores that problem zero. There is
no rubric: the score is the tests.
