## [2020-05-25] Frank/Karl discuss test suite status, roles/positions, etc.

Test coverage is far from complete right now.  The incidents code has
*some* coverage via feature tests; the scheduling code has basically
none.  Of the 6500 lines of Ruby in the application, there are now
3100 or so lines covered by feature tests, and all the unit tests
together cover 4400 lines.

(For context, the three main things in DCSOps are: Admin, Scheduling,
Incidents.)

A Rails upgrade is medium risky right now.  The app will likely remain
usable and downtime due to the upgrade should be low (assuming we've
done the manual smoke tests).  People will be able to create incidents
and do common operations.  But there will likely problems in code that
is run less often, say, something like the VC connection importer that
runs twice a day.  Or, for another example, NY has extra business
logic written in to the app, enabled through some special
configuration changes.  If that were to break in the upgrade, we would
probably only find out about it after the fact.

But time-wise, we can't afford to make the test suite perfect before
doing the [Rails
upgrade](https://github.com/redcross/arcdata/issues/126), followed by
["The Big 185"](https://github.com/redcross/arcdata/issues/185),
followed by the actual realignment changes.

Therefore, we'll commence the actual work but continue adding tests as
a background activity (roughly one or two new tests a day).  We won't
get perfect test coverage this way, but we'll at least reduce the
risk-per-change.  Note that the test-writing process up till now has
been about learning, so it's been serving a double purpose.  It will
continue to help with learning, but less and less so as we understand
more and more.

## [2020-05-11] Frank/Karl kickoff meeting about One Red Cross realignment.

- Frank to start on [#126](https://github.com/redcross/arcdata/issues/126) (Rails upgrade).
  Will upgrade to latest Rails as of today.  Also will clean up related issues
  and pull requests (e.g., [#157](https://github.com/redcross/arcdata/issues/157),
  [#184](https://github.com/redcross/arcdata/issues/184).

- Frank to start on [The Big #185](https://github.com/redcross/arcdata/issues/185).
  See also Frank's email "Region migration information and estimate"
  from July:

      From: Frank Duncan
      To: Karl Fogel
      Subject: Region Migration Information and Estimate
      Date: Wed, 3 Jul 2019 10:25:06 -0500
      Message-ID: <CAK=Dgqf6OZMP0mp6eZ+UYvkCWXD9M0nTXfim6n_E6cbgKDnCuA@mail.gmail.com>

- Frank to upgrade our staging server to master.  (It may have
  occasional small changes that are supersets of master, when we're
  testing something, but the norm will be that staging doesn't diverge
  far from master.)  We will point this staging server to either Prod
  SSO or Staging SSO as needed.

- Karl to set up Meeting Notes area (done -- that's here).

- Frank and Karl made sure Frank has access to the private notes area.
  Sometimes an issue may involve PII or other sensitive data, and in
  those cases, we use the private notes area, although these public
  notes may mention the matter of course.

- Karl to work on getting us test accounts in ARC SSO.

- Karl has confirmed start of work to ARC HQ.

- Karl has let Jim know that Frank would like to call Jim,
  and given Jim Frank's number.

- Frank to get smoke-test instructions from Jim.

- Karl to get Frank the list of what's included in the SOW.  **DONE**: See the [Work Plan](https://github.com/redcross/arcdata/wiki/Work-Plan).
