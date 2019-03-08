This page contains a meeting summary from the Kirby Guild meeting, held on March 6th, 2019.

## Setting the stage

This time, the "Kirby Guild" had a visit from Lyngby, instead of having a virtual meeting, everyone was in the same physical location

The meeting had a lot of conversational dialog going on (re-iterating decisions from previous meetings etc.), hence not really suited for a summary. This is the "best effort" trying to capture any decisions, and summarize (in very broad terms) what went on. 

## Mandate for "Kirby Guild"

The mandate for the "Kirby Guild" is:
- Meet once per week to facilitate progress of the Kirby Designsystem (where the meeting has a set length of one hour).

## New resources

The Kirby Designsystem will have an additional, 2 new "full time" (dedicated) resources (from Trifork) added to ensure progress - hopefully leading to no developers / teams waiting for components to be created. They will be working in close association with the Kirby Guild (and be participating in future meetings)

## Choosing a "backing UI framework"

There's been an ongoing investigation task, evaluting a "common starting point" for basing "simple" UI-components on (for web-clients). The choice has been between:

- using native web components (and creating our own components, where one is not present, eg. a toggle)
- using [https://ionicframework.com/](Ionic Framework) (presenting UX mimicking the host platform)
- using [https://material.io/design/](Material Design) / [https://material.angular.io/](Angular Material) which would provide a similar UX regardless of the host platform)

We came to the conclusion "to go" with the **[https://ionicframework.com/](Ionic Framework)**.

## Open Source licensing

The Kirby Designsystem is provided under the [https://opensource.org/licenses/MIT](MIT license). When using other licensed product, in case their license conflicts with the [https://opensource.org/licenses/MIT](MIT license), they should be provided as a [https://nodejs.org/en/blog/npm/peer-dependencies/](peer dependency). 

[https://www.highcharts.com/](Highcharts) is also provided through the same mechanism, although their licensing policy does dictate when a "end produc"t uses their chart (even open source), a license must be acquired. Hence, we need to acquire an Open Source license for the [https://cookbook.kirby.design](Kirby Cookbook). 

A task of acquiring a license, has been created (see [../issues/135](#135)).