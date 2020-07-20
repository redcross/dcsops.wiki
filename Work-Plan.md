# High-Level Plan of Work

* **May 11 - May 25**: Improve test coverage.  This serves two purposes: it
  makes future changes less risky (because that's what increased test
  coverage does), and it also helps us learn all corners of the code
  base.

* **May 26 - appx June 5**: Complete Rails upgrade
  ([#126](https://github.com/redcross/arcdata/issues/126)), as
  prerequisite for just about everything else we are doing.

* **June 6 - June 10**: Update entity names and relationships
  throughout the application
  ([#185](https://github.com/redcross/arcdata/issues/185)).

* Get spreadsheets from Jim so we can convert them to scripts.

* **June 17**: Completion of ([#185](https://github.com/redcross/arcdata/issues/185))

* **June 18 - August 1**: Do everything else in the FY20 change list.
  The order of events in this phase will be determined based on what
  we've learned from the previous steps; watch this space for more.

All dates are in 2020; all dates are estimates.  See the [Meeting
Notes](Meeting-Notes) page for a detailed look at status and progress.

# Detailed Schedule for Home Stretch

* **July 3**: *Create new scopes and regions.*

  Jim will create the new scopes and regions in DCSOps, that is,
  create the slots into which new information will go.  We know that
  Some of these will still need to get updated after they're created
  -- e.g., to configure a new Twilio number, which timeline entries
  are mandatory and which are not, etc -- based on information Jim is
  continually collecting from regions.

* **July 6**: *Inform regions of upcoming VC interregnum.*

  Jim will inform the regions that next week we will be turning off
  the connection to VC for a minimum of two weeks.  Anything they need
  to get into DCSOps, they need to do it before July 13th.

* **July 8**: *Completion of new (realigned) region data.*

  By this time, Frank should have received all spreadsheet(s) from Jim.

  Jim is going to give Frank each spreadsheet as it is completed, by
  attaching them to a new issue that Jim will create
  ([#255](https://github.com/redcross/arcdata/issues/255)).  

  Frank will version them in an `etl/data/` subdirectory in the
  repository, and version related ETL scripts in `etl/`.  We'll remove
  all that after the realignment is done, but we still want it all to
  be versioned and in the repository history.

* **July 10**: *Completion of admin console review.*

  By now, Jim will have gone through the admin console and identified
  on a menu-item-by-menu-item basis which items will get deleted, and
  which items will be maintained and/or modified.  This is everything:
  MOTD, home page links, dispatch configurations, etc.

* **July 10**: *Start using new VC data import query.*

  The new unified VC query tool will be in place and will be used by
  DCSOps Staging to transfer data from VC Prod to DCSOps Staging.
  (Note that VC itself is not yet realigned at this point; we're just
  making sure the new query format works.  It should continue to work
  after VC is realigned, naturally.)

* **appx July 10**: *Get feedback from staging site.*

  Jim and regional contacts to test current DCSOps staging site and
  send in feedback.

* **July 13**: *Disconnect DCSOps Prod from VC Prod.*

  DCSOps Production stops importing data from Volunteer Connection
  (Prod) today, after doing this morning's import.

* **July 14th**: *Connect DCSOps Staging to VC Prod.*

  Connect DCSOps Staging to VC Production.

* **July 15 - August 1**: *Region-by-region realignment and testing.*

  As each realigned region appears (in realigned form) in VC Prod,
  it'll show up, after a day or two of buffer time, in DCSOps Staging.
  Once it does, Jim will then contact the appropriate regional admin
  contact and ask them to test DCSOps Staging.

  (Frank will be refreshing DCSOps Staging manually as needed, most
  likely every morning.)

  Jim will be the conduit for any configuration changes the regional
  admins need to request.  This is because it won't work for them to
  make such change in DCSOps Staging (there is no staging->prod data
  flow for DCSOps).  So instead, Jim will pass those requests on to
  Frank, and Frank will make sure to script them up so they appear in
  DCSOps Prod once we go live with realigned DCSOps Production.

* **August 1**: *Put realigned DCSops into production.*

  Push fully-realigned-and-tested DCSOps to Production, and have
  DCSOps Prod resume importing data from VC Prod.

* *Work that will happen at some point during the above schedule.*

  Frank notes that VC is going to change how they export and what data
  they export, and Frank will make the necessary adjustements in
  DCSOps to handle that.  We just can't say yet exactly when that work
  will happen, because it depends on when VC completes their query
  tool report.

# Summary of "One Red Cross" geographic changes affecting DCSOps

* Cascades:

  - Cedes three counties (Baker, Union, Wallowa) to the Idaho-Montana Region
  - New regional name: "Oregon"

* Idaho-Montana:

  - Acquires three counties (Baker, Union, Wallowa) from the Cascades Region
  - Cedes two counties (Asotin, Garfield) to the Northwest (Washington) Region
  - Joins to the Pacific Division

* Gold Country:

  - Acquires four counties (Del Norte, Humboldt, Lake, Mendocino) from the Northern California Coastal Region
  - Cedes two counties (San Joaquin, Stanislaus) to the Northern California Coastal Region
  - New regional name: "Northern California"

* Northern California Coastal:

  - Acquires two counties (San Joaquin, Stanislaus) from the Gold Country Region
  - Acquires one county (Merced) from the Central California Region
  - Cedes four counties (Del Norte, Humboldt, Lake, Mendocino) to the Gold Country Region
  - New regional name: "California Coastal"

* Dakotas:

  - Merges with the Minnesota Region
  - New regional name: "Minnesota-Dakotas"

* Minnesota:

  - Merges with the Dakotas Region
  - Acquires one Minnesota county (Houston) from the Wisconsin Region
  - New regional name: "Minnesota-Dakotas"

* Kansas, Nebraska & SW Iowa:

  - Kansas and Nebraska & SW Iowa split
  - Kansas merges with the Oklahoma Region and joins the Southwest and Rocky Mountain Division.
  - Nebraska & SW Iowa merges with the Iowa Region
  - Kansas and Nebraska & SW Iowa continue to use DCSOps independently of each other.
  - New regional names: "Nebraska-Iowa" and "Kansas-Oklahoma"

* Chicago & Northern Illinois:

  - Merges with the Central & Southern Illinois Region
  - Cedes one county (Jo Daviess) to the Iowa Region
  - New regional name: "Illinois"

* Central & Southern Illinois:

  - Merges with the Central & Southern Illinois Region
  - Acquires two counties (Lee, Van Buren) from the Iowa Region
  - Cedes five counties (Hardin, Johnson, Massac, Pope, Pulaski) to the Kentucky Region and seven counties (Edwards, Galatin, Lawrence, Saline, Wabash, Wayne, White) to the Indiana Region
  - New regional name: "Illinois"

* Greater New York:

  - Cedes counties to the Northeast New York Region
  - Dispatches for New Jersey and Eastern New York

* New Jersey:

  - Becomes a DCSOps user with incidents dispatched by Greater New York.

# FY 20 change list

## System

* Coordinate with the Red Cross Volunteer Connection team to import data from Volunteer Connection via a new single data export.

  Status: **In progress; coordinating with VC team**

  ([#215](https://github.com/redcross/arcdata/issues/215), [#138](https://github.com/redcross/arcdata/issues/138))

  *(est: large)*

* Change entity names throughout application to align with Red Cross nomenclature.  For example: "Chapter" -> "Region"; "Counties"+"Territories" -> "Response Areas"; "Roles" -> "Capabilities"; etc.

  Status: **In Staging**

  ([#185](https://github.com/redcross/arcdata/issues/185)) 

  *(est: large)*

## Configuration

* Create new Regions. 

  Status: **Awaiting input data from Red Cross (see below)**

  *(est: medium)*

* Automate the adjustment of positions, roles, shifts, etc (batch operation based on spreadsheet input received from Red Cross):

  Status: **In progress; awaiting input data, but have determined template**

  ([#255](https://github.com/redcross/arcdata/issues/255)) 

  *(est: medium)*

  - Create new Response Areas for all Regions
  - Great new Positions for all Regions
  - Assign new Roles to all Positions
  - Create new Shift (Time) Groups for all Regions
  - Create new Shifts for all Regions
  - Create new Notifications for all Regions

## Administrative Console

* Changes to the administrative user interface to accommodate the adjustments listed above. 

  *(est: No estimate because already accounted for in above work.)*

## Incidents

* Create and display new regional boundaries maps. 

  Status: **Code Complete, Merged to main**

  ([#253](https://github.com/redcross/arcdata/issues/253)) 

  *(est: small)*

  (Note: Map boundaries were maintained in a Google Fusion table, and
   all we did was go and reference that table.  We can just get those
   boundaries from our own team, exported from ARC-GIS, and display
   them.  The only reason boundaries went away in the first place is
   that the Google Fusion table went away.)

* For "Recent Incidents", display the street name between the city and incident number.  

  Status: **Code Complete, Merged to main**

  ([#143](https://github.com/redcross/arcdata/issues/143), [#208](https://github.com/redcross/arcdata/issues/208)) 

  *(est: tiny)*

* After clicking "Submit Incident Report", bypass the "Currently Open Incidents" page and go directly to the "Create Incident" page.

  Status: **Code Complete, Merged to main**

  ([#198](https://github.com/redcross/arcdata/issues/198), [#209](https://github.com/redcross/arcdata/issues/209)) 

  *(est: small)*

* Paginate the "Currently Open Incidents" page

  Status: **Code Complete, Merged to main**

  ([#223](https://github.com/redcross/arcdata/issues/223)) 

  *(est: small)*

* Create a link to access the "Currently Open Incidents" page (see below).

  Status: **Code Complete, Merged to main**  (Note: Was done as part of #198 bove)

  ([#199](https://github.com/redcross/arcdata/issues/199)) 

  *(est: tiny)*

* Fix the "Current Activity..." link.

  Status: **Code Complete, Merged to main**

  ([#224](https://github.com/redcross/arcdata/issues/224)) 

  *(est: tiny)*

  (`incidents/CHAPTER_SHORTNAME/incident/activity`)

* Change "Submit Incident Report" button to "Submit Incident Report: Manually".
  (That's the unscripted version.)

  Status: **Code Complete, Merged to main**

  Add "Submit Incident Report: Dispatch Console" button.

  (That's the scripted version.)

  ([#225](https://github.com/redcross/arcdata/issues/225)) 

  *(est: tiny)*

* Create a way for closing open incident reports listed on the "Currently Open Incidents" page without having to complete all mandatory fields.

  Status: **Code Complete, Merged to main**

  ([#201](https://github.com/redcross/arcdata/issues/201)) 

  *(est: medium)*

  (`incidents/CHAPTER_SHORTNAME/incident/needs_reports`)

* Allow up to 20 flex responders to be listed on the responder console.

  Status: **Invalid, Issue Closed**

  ([#128](https://github.com/redcross/arcdata/issues/128)) 

  *(est: tiny)*

* Permit resending of recruitment messages from the Responder Console and individual messaging to unassigned responders.

  Status: **Code Complete, Merged to main**

  ([#140](https://github.com/redcross/arcdata/issues/140)) 

  *(est: medium)*

* In the Responder Console, increase the size of the Recruitment message window so that the full message can be seen and edited.

  Status: **Code Complete, Merged to main**

  ([#141](https://github.com/redcross/arcdata/issues/141)) 

  *(est: tiny)*

## Dispatch Console

* Change the "NorCen Dispatch Console" homepage link so that users bypass the "NorCen Dispatch DAT Incidents" and "Disaster Dispatch/New Incident" page and land on the "Dispatch New Incident" page where they can immediately start creating a new incident.

  Status: **Code Complete, Merged to main**

  ([#209](https://github.com/redcross/arcdata/issues/209))

  *(est: small)*

* On the "Disaster Dispatch" page accessed via clicking the "NorCen Dispatch Console" homepage button and then the "Dispatch Console" button, create a way to de-list or close the incidents listed under the "Dispatching Incidents" heading.

  Status: **Code Complete, Merged to main**

  ([#211](https://github.com/redcross/arcdata/issues/211)) 

  *(est: large)*

* On the page presented after a new incident is created using the "NorCen Dispatch Console", modify text.

  Status: **Code Complete, Merged to main**

  ([#212](https://github.com/redcross/arcdata/issues/212)) 

  *(est: tiny)*

## Third-Party Call Centers

DirectLine is a third-party call center currently dispatching
incidents for the Cascades, Gold Country and Northern California
Coastal Regions.

* Add the Idaho-Montana and Minnesota-Dakotas Regions to DirectLine.

  Status: **No longer valid**

  *(est: tiny)*

* Ensure compatibility between DCSOps and DirectLine systems for all using Regions: 1. DCSOps schedule exports; 2. DirectLine-triggered incident report creation and notifications.

  This isn't a development project, but rather validate that everything is operating correctly in production after everything is pushed.

  *(est: small)*

# FY 21 change list

## System

* Update Rails to to the latest viable version.

  Status: **Mostly done; awaiting merge cleanup**

  ([#126](https://github.com/redcross/arcdata/issues/126), and see also [#157](https://github.com/redcross/arcdata/issues/157))

  *(est: large)*

* Update third-party upstream open source code dependencies (e.g., Bootstrap, Font Awesome) to the latest viable version, both for behavioral reasons and to strengthen the application's security profile.

  *(est: medium)*

* Move application code to the `redcross/dcsops` repository on GitHub.

  *(est: small)*

## Incidents

* Create a "Response Status" field separate from "Incident Types".  (Not related to the Heroku upgrade, but should be included in this phase of work because it is causing issues in the system today.)

  Status: **First pass done, awaiting design feedback, in branch 205-create-invalid-reason-field**

  ([#205](https://github.com/redcross/arcdata/issues/205)) 

  *(est: medium)*

## System

* Change the transactional e-mail provider from Postmark to SendGrid.

  Status: **Because this involves a third party dependency, will wait until after #126 (above) is merged**

  ([#213](https://github.com/redcross/arcdata/issues/213)) 

  *(est: small)*

## Contact Info

* On the "Contact Info" button, add the phrase "Text messaging not enabled" to encourage volunteers to set their mobile phone preferences.

  Status: **Code Complete, In Branch 189-add-messaging-to-contact-button**

  ([#189](https://github.com/redcross/arcdata/issues/189)) 

  *(est: small)*

* Move "Contact Settings" up under "Contact Info" to increase visibility.

  Status: **Code Complete, In Branch 190-move-contact-settings**

  ([#190](https://github.com/redcross/arcdata/issues/190)) 

  *(est: tiny)*

* Change wording of "Contact Settings" message.

  Status: **Code Complete, In Branch 191-update-contact-settings-wording**

  ([#191](https://github.com/redcross/arcdata/issues/191)) 

  *(est: tiny)*

## DAT Scheduling

* Add a "Shift Notes" link (`https://www.dcsops.org/scheduler/shift_notes`) to the "DAT Scheduling" page.

  This got scoped increased to including a popup on the responder console to
  display current shift notes if there are any to display.  So technically
  the estimation moved to "small," but it was worth it for the functionality
  improvement.

  Status: **Code Complete, In Branch 207-shift-notes-link**

  ([#207](https://github.com/redcross/arcdata/issues/207)) 

  *(est: tiny)*

* DAT Scheduling (main page)

  - Update "Welcome" language.

    Status: **Code Complete, In Branch 186-update-schedule-welcome-text**

    ([#186](https://github.com/redcross/arcdata/issues/186)) 

    *(est: tiny)*

  - Remove Spreadsheet links.

    This definition changed to be removing the grid, and renaming "Spreadsheet."  And by removing grid, we mean
    ripping it out of the codebase.

    Status: ***Code Complete, In Branch 187-rename-spreadsheet**

    ([#187](https://github.com/redcross/arcdata/issues/187)) 

    *(est: tiny)*

  - Fix malfunctioning "Show Roster" hyperlink.

    Status: **Code Complete, In Branch 148-fix-show-roster-link**

    ([#148](https://github.com/redcross/arcdata/issues/148)) 

    *(est: medium)*

  - Next to "Current On-Call Team", enlarge the "See all" link to the size of the adjacent text and make boldface.

    Status: **Code Complete, In Branch 192-enlarge-see-all**

    ([#192](https://github.com/redcross/arcdata/issues/192)) 

    *(est: tiny)*

  - On the page accessed by clicking on the "See all" link, delete "On Call Schedule", the days, months, dates and time block.

    Status: **Code Complete, In Branch 193-remove-on-call-times**

    ([#193](https://github.com/redcross/arcdata/issues/193)) 

    *(est: tiny)*

  - Under "Current On-Call Team", delete the days, months, dates and time blocks.

    Status: **Code Complete, In Branch 194-remove-schedule-time-blocks**

    ([#194](https://github.com/redcross/arcdata/issues/194)) 

    *(est: tiny)*

  - Move "Available Shift Swaps", up under "Your flex availability".

    Status: **Code Complete, In Branch 195-Rearrange-scheduling-page**

    ([#195](https://github.com/redcross/arcdata/issues/195)) 

    *(est: tiny)*

  - Move "Your Recent Responses" up under "Available Shift Swaps".

    Status: **Code Complete, In Branch 195-Rearrange-scheduling-page**

    ([#196](https://github.com/redcross/arcdata/issues/196)) 

    *(est: tiny)*

## Incidents

* In Incident Details, make changes to the "Damage Assessment" section to reflect the Red Cross' current Direct Client Assistance (DCA) model.

  Status: **Invalid, Issue closed**

  Sigh.  See [Jim and Frank's
  meeting](https://github.com/redcross/arcdata/wiki/Meeting-Notes#2020-06-22-430pm-et-frank--jim-meeting-about-dispatch-console)
  about this.  Much of this work is now obsolete because Red Cross is
  moving away from the DCA and back toward the older model, albeit
  with some changes that we can easily incorporate.  See branch
  [`173-damage-assessment`](https://github.com/redcross/arcdata/tree/173-damage-assessment),
  though note that much of what's on that branch will now never be
  deployed.

  ([#173](https://github.com/redcross/arcdata/issues/173)) 

  *(est: medium)*

* For attachments, increase the file size capacity.

  Status: **Code Complete, In Branch 204-increase-attachment-size**

  ([#204](https://github.com/redcross/arcdata/issues/204)) 

  *(est: small)*

## Administrative Console

* Calculate time spent responding for each responder and export the result to Volunteer Connection. 

  ([#215](https://github.com/redcross/arcdata/issues/215))

  *(est: No estimate, because this work will probably just be done as part of issue [#215](https://github.com/redcross/arcdata/issues/215)*, as described in the FY20 SOW.)

## Incidents

* In the incident Timeline, increase the font size of entry labels and the space between entries to improve readability.

  Status: **Code Complete, In Branch 203-style-incident-timeline**

  ([#203](https://github.com/redcross/arcdata/issues/203)) 

  *(est: tiny)*

# Extra change list

These changes aren't part of the original statement of work, but we're
including them here to help track them.

## Admin

* On admin MOTD, use "All Regions" (instead of blank) for global message.

  ([#254](https://github.com/redcross/arcdata/issues/254))

  Status: **Code Complete, In Branch 254-motd-admin-default-value**

  *(est: tiny)*

## DAT Scheduling

* Output json for `/scheduler/on_call`

  This may change to a more substantial project (medium sized), rather than what's
  listed in the issue, which would be small.

  ([#254](https://github.com/redcross/arcdata/issues/254))

  *(est: small - medium)*

