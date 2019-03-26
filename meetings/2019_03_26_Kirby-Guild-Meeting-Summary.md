This page contains a meeting summary from the Kirby Guild meeting, held on March 26th, 2019.

## Setting the stage

This time the meeting had an agenda, and was conducted by a draftman... the summary for this week's meeting should be of a somewhat higher quality, that those of the previous weeks.

## Component status

Now on cookbook.kirby.design.

Sorted by status (ready comes to the bottom of the list, just above “under consideration”), then by “in development” and then “planned”, finally sorted by priority (segmented control before Badge etc.)

Components are grouped, can then be expanded to see the specific component (sub component)

Able to navigate to “ready”-components, will take you to the showcase.

UX linking with Zeplin.

When component is planned, but not done… it’s linked to the Github issue (using new template with checklist, links, images etc.). 

The new template generates a working list, which also integrated into the Github project board.

The status of the code is automatically derived from Github when the Github project board is updated, it’s automatically propogated to the Component Status page.

Versioning: 0.1 (walking skeleton) -> … versions in-between … -> 1.0 (release). To get to version 1.0, a UX’er needs to sign-off on it (goes into the template).

The component status page may be automated further, the sorting may be exchanged for a toggle (finding ready components can be somewhat tricky).


## Aligning with UX 

### Aligning Color names / structure

The ”Alert”-color will become the “Warning”-color (to align with Ionic)

Automating variants (tint, shade etc.)

Tint and Shade can be automatically calculated by SASS (Ionic does the same thing, tint is the color mixed with 10% white, shade is mixed in with 10% black.

### Status of Zeplin project

Quite a few of the components (in the “Component Status”-page) are not referred to in Zeplin, since they’re not in currently added. This is due to the fact that the component design is driven from the DRB-project (limitations in referral of components).

There’s a need for seeing Components in a context (“yes, we have a eg. SegmentedControl, but how is it used?”). A prototype may be added to Zeplin, to get the context
