---
id: hr-reports-rollups
title: HR Reports II — Joins & Rollups
summary: >-
  Join the people-analytics team for a harder backlog: write the three payroll and overtime reports
  finance and HR are waiting on, and find out why the department summary says
  Finance has eight people when it has five.
difficulty: intermediate
track: sql
estimatedMinutes: 90
stack:
  - MySQL 8.4
  - SQL
objectives:
  - Follow a fact across several tables to exactly the rows a report needs
  - Summarise rows per department and per person to an exact output contract
  - Keep or drop a summary row by a condition on the summary itself
  - Reproduce and fix a wrong-number defect from a bug report, not an error message
prerequisites:
  - Joins, including keeping rows that have nothing to match (HR Reports I covers this)
  - A first look at aggregate functions
  - A GitHub account
templateRepoUrl: https://github.com/coding-eval-test/scenario-hr-reports-rollups
workItems:
  - id: S1
    type: story
    title: Pay slip lines
    points: 20
  - id: S2
    type: story
    title: Department payroll cost
    points: 20
  - id: S3
    type: story
    title: Overtime watchlist
    points: 20
  - id: B1
    type: bug
    title: Department headcount is too high
    points: 20
regressionPoints: 20
published: false
order: 2
---

## The situation

The same mid-sized employer, the same HR database, a harder backlog. Payroll wants the
last pay run of the quarter line by line, finance wants each department's gross cost
per pay run, and the people team wants to know who is working sustained overtime. And
the department summary finance reads every month reports more people than the
departments have.

## What you get

A MySQL database that is already running, with realistic sample data to explore, a
documented schema, and a test suite that ships red for every work item and green for
every report that already works. Each report is one query in its own file. The tests
are there to run, not to write — you work in SQL.

## How you are assessed

Every push runs the grading workflow and writes a scorecard. Each work item scores
its points only when all of its tests pass. Existing reports are worth 20 points on
their own. A rubric in the repository covers what tests cannot see.

This is the second of three HR Reports scenarios. It stands on its own — you do not
need to have finished the first — and the third goes on to subqueries over the same
database.
