## Labels List

Labels are intended to be used in groups.  Some of these (`high-priority`, `medium-priority`, `mild-annoyance`) are specifically about the priority of the issue for users.  Others (`need-more-info` and `quick-fix`) have more to do with how the bug will be perceived by developers, though they may be relevant to users as well.  A bug might be both a `medium-priority` and a `quick-fix`, or a `mild-annoyance` and `need-more-info`.

- __affects-dispatch__: Only visible to / problematic for dispatch users.  Regular volunteer users are not affected. The number of users that can see a bug can have an effect on how to prioritize it.
- __affects-volunteers__: Only visible to / problematic for volunteer users.  Dispatch-level users do not have the problem.  Again, if more users are bothered by the issue then it may have a higher priority.
- __done-needs-merge__: Fixed on a branch, but needs to be merged into master.
- __deferred__: On hold.  Not to be fixed at the moment.
- __high-priority__: Deemed to be exceptionally important; needs to be fixed as soon as possible.  These are usually bugs that are having a noticeable impact on users and preventing proper use of the system.
- __medium-priority__: Should be fixed soon, but isn't as much of a "showstopper" as the high-priority label implies.  Users likely have a workaround, but the bug is still slowing them down.
- __merged-needs-deploy__: Done and merged to master (or deployment branch), but has not been deployed to production server(s).
- __mild-annoyance__: Doesn't really impact work flow, but is still a problem for users.  Lowest priority.
- __need-more-info__: Unclear explanation and/or lacking a reproduction case.  More information requested from the reporter or someone else with knowledge of the issue.
- __quick-fix__: Indicates an easy bug to handle, independent of severity on the user side.

More labels will be added as needed.  We will continue to document them here.