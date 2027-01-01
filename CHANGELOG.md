## workspace-site-g03.9-skill.43.1 · Control a comparison while files are loading

- Continue uses the visible selection when both reports are attached. This removes a repeated choice in Persian and English.
- Stopping the comparison during a file read prevents a late result or download. A later request can reuse the selected files and units.
- Tested cancellation during either read and verified the CSV from a new comparison with a leading-zero reference and a stock change to zero.

## workspace-site-g03.9-office.57 · Reach every desk on a phone held sideways

The room and tool shortcuts now share the first screen on short landscape displays. Visitors can pick any of the three desks without scrolling first. The portrait and desktop layouts stay the same. We checked both languages with touch and keyboard controls in Chromium and WebKit.

## workspace-site-g03.9-office.56.5 · Keep the selected appearance when opening a tool

The updated mobile layout brings the three desks into view earlier. In supported browsers a visitor can choose light or dark on the home page and keep it when opening a tool in the same tab, even with referrer information disabled. Direct visits and browsers that lack the Navigation API fall back to the device setting.

## workspace-site-g03.9-studio.53 · Explore the office and start a file comparison

The public office gives Rad, Saman and Arad distinct desks. Browser history returns visitors to the same desk, and the home page restores its selected appearance when visitors return to it. Saman’s built-in guide starts a CSV comparison from a short Persian or English request. Files stay in the browser, with original line details for standard three-column files and a download of confirmed changes.

## workspace-site-g03.9-lines.1 · Find the original line in Saman

When comparing two standard three-column CSV files, users can expand a short summary to see which file and original line need attention. Multiple issues on one line stay together. The checks run in the browser and keep cell contents out of the diagnostic list. Comparison and export behavior remains unchanged for mapped files and two-column inputs.

## workspace-logic-g03.9-inputquality.1 · File checks for Saman

The local file inspector flags each affected line once, including duplicate references, missing prices and missing stock. A recorded zero remains valid. Tests covered Persian text and up to 5,000 rows. The inspector only returns line numbers and issue codes. This update covers local validation, ahead of integration into the public interface.

## workspace-logic-g03.8-office-job.2 · Safer recovery of Saman jobs

The local office workflow checks the saved result and its preparation record before displaying a recovered job. In tests, retrying a valid request did not create a second result, and a mismatched record disclosed no total. This release covers the tested logic only.

## workspace-site-g03.9-motion.3 · Smoother desk selection

On small screens, selecting a desk keeps the office in place as its controls open. The page leads directly to that desk’s action. Reduced motion uses an immediate transition. English and Persian checks covered both themes, keyboard input and touch.

## workspace-logic-g03.9-recheck.1 · Recheck stored comparison results at read time

Saman now rechecks the available evidence when a manager reads a saved comparison. In local tests, expired and withdrawn previews stopped showing as current. These checks used synthetic records and did not write to a storefront.

## G03.9-report-focus.1 · Stock review filter

Managers can narrow a read-only report to products whose proposed stock falls from a positive quantity to zero. Reference search and pagination work within this selection while the original totals stay visible in the summary. Tested locally in two languages with 5,000 synthetic rows. No live stock or store was changed.

## G03.9-report-host.2 · Scoped report previews

The Saman desk keeps a single read-only preview tied to the selected workspace. It checks the response on arrival and clears expired or cancelled results. Tests in two languages covered 5,000 synthetic rows and verified that later changes cannot alter the preview. The feature remains isolated from live stores.

## G03.9-homefast.1 · Faster office home

The Persian and English home pages load the existing office scene with five fewer requests. In controlled browser runs, the median time until desk selection improved by 46 to 186 ms across the tested configurations. Checks covered both themes, reduced motion, keyboard navigation and touch emulation. Actual timing depends on the device and network.

## G03.9-deadline.1 · Server timed previews

A read-only preview can now tell a host how long its results remain current. A backward clock reading invalidates the response. The change passed local comparisons in two isolated offices, including a 5,000-row file. No production connection was enabled.

## G03.9-private-desk.4 · Keep file work and skill estimates at one desk

The isolated Saman desk brings file work and estimates together. Changing the selected office clears the old file result, including after reattaching a panel. File actions remain locked until a verified service connection is available.

## G03.9-fast.1 · Shorten the directory loading path

The Persian and English team pages need four fewer initial requests in controlled browser tests. The search, desk links and existing role descriptions stay the same. Actual load time varies by network.

## G03.9-find.1 · Find people and roles in the directory

Search the existing directory in Persian or English without sending queries to a server. Three working desks remain accessible during filtering. Clearing the search restores the previous department view.

## G03.9-wpview.2 · Verify preview evidence before showing changes

Saman checks current authorization and the original comparison before returning a read-only summary. Verified with synthetic stores in isolation. No live store is connected.

## G03.9-report.1 · Review a large comparison in a compact report

The isolated English and Persian report keeps at most 20 changes on screen at once, preserves references with leading zeros and clears expired results. Verified in two browser engines with synthetic data. Live office integration is pending.

## G03.9-guide.2 · Clarify supported CSV headers on the team page

The English and Persian file guides now include exact CSV headers for price and stock comparisons. Two-column files can use either order, even when the exports differ.

## G03.9-columns.1 · Allow either column order in Saman comparisons

Saman reads reference and price or stock in either order in each CSV. Explicit Persian and English headers remove the need to rearrange exports. Ambiguous headers are rejected before results can be downloaded.

## G03.9-attach.2 · Keep selected files when switching Saman comparison modes

Users can choose files before or after their comparison request. Replacing a file requires a fresh currency selection for that file. Processing stays in the browser.

## G03.9-wpmetric.4 · Compare price or stock separately against WordPress snapshots

Saman now checks two-column files against synthetic WordPress stores while preserving the other field exactly. Replays require the original comparison evidence. Tested locally in Persian and English, without live access or store updates.

## G03.9-wpfresh.5 · Recheck all sections of a WordPress comparison

Saman can recheck one large file comparison without requesting the file again. Each section must be newer than the preview and consistent with it. Tested with synthetic stores only. No live store access, updates or charges.

## G03.9-wpbatch.2 · Check complete file coverage across WordPress sections

Saman can preview one file against multiple separately authorized sections in local testing. Missing or expired sections stop the comparison. Verified with synthetic stores and up to 5,000 products. No live store connection or writes.

## G03.9-phrase.5 · Use everyday requests at three Workspace desks

The three desks recognize a limited set of Persian and English requests for file comparisons and lookups. Quotation marks distinguish word-only references from instructions. Processing stays in the browser.

## G03.9-wpcheck.2 · Recheck WordPress comparisons before further review

A second read checks for changed prices or stock after a file preview. Replayed snapshots require a fresh comparison. Tested with synthetic stores only. No live store connection, writes or charges.

## G03.9-team.2 · Open a desk directly from the employee directory

Three quick links take visitors straight to the matching message field. The optional CSV guide now explains which files each desk accepts, including price-only and stock-only comparisons for Saman. Directory entries and desk logic are unchanged.

## G03.9-wpread.3 · Validate local WordPress snapshots before CSV comparison

The local adapter compares a CSV with a WordPress connector snapshot and checks the source again after reading. Tests used two synthetic stores, including zero stock, revoked approvals and stale snapshots. No live account, product changes or charges are involved.

## G03.9-motion.2 · Animate desk selections in the Workspace lobby

Rad nods, Saman types and Arad lifts his pen when visitors approach a desk. The camera keeps the artwork in view when users switch between desks. Motion stops when the scene is hidden and respects reduced motion preferences. Direct access to all three desk tools remains available.

## G03.9-aidesk.5 · Separate optional model estimates from staff rates

A local check previews estimated model costs in USD separately from active time in tomans. It requires a valid matching contract and explicit skill selection. Tested with synthetic data. No model calls, charges or live deployment.

## G03.9-chat.2 · Start desk tasks with short commands and attachments

Rad, Saman and Arad accept short commands in English and Persian. Pick a suggested action or attach a CSV from the first view. Processing stays in the browser, with no external model or account access.

## G03.9-single.1 · Compare inventory or prices from two-column reports

Saman now compares two stock reports without a currency field or two price reports in a matching unit. Separate templates and exports preserve references and distinguish missing data from zero. The original three-column workflow remains the default. Files stay in the browser.

## G03.9-skills.5 · Preview optional skills at one Saman desk

The desk shows a single base rate, hourly additions for selected skills and active-time estimates. It withholds inconsistent history and separates setup costs. Verified in an isolated office. Live prices, account changes and debits remain disabled for this feature.

## G03.9-aipre.3 · Estimate model costs across skills

A read-only check now compares optional model work against shared task and employee budgets. It distinguishes pending reservations from new estimates and flags conflicting records. Tested offline with synthetic inputs. No paid model calls or debits are enabled.

## G03.9-focus.1 · Filter and export confirmed changes at the Saman desk

Review price changes, stock changes or both from one desk. The exported columns and reasons follow the selection. Missing references remain unknown and files stay in the browser.

## G03.9-map.2 · Choose columns for each inventory file

Saman now handles CSV exports with extra columns or different separators. Users preview and confirm the reference, price and stock columns for each file before comparing. Uneven rows are rejected to prevent prices and quantities from shifting. Standard three-column files keep their direct workflow. The comparison runs in the browser without updating a store.

## G03.9-quote.5 · Cost estimates at the Saman desk

In isolated testing, the authenticated desk now separates a one-time design estimate from charges for active time. The screen clears old amounts and rejects conflicting or expired estimates. The check starts no work and makes no debit. Live use still requires an approved rate source and a separate rollout.

## G03.9-art.1 · A clearer view of the three workstations

The Workspace home now gives each teammate distinct equipment and a clearer working posture. More of the office fits above the fold on small screens. In the 390 px browser layout the header shrank from 157 to 55 px, with smaller first-load assets. The existing tour and file tools remain unchanged.

## G03.9-office-ui.1 · Private Saman desk in local review

The bilingual office interface supports a file handoff and result retrieval. Returning to the tab hides previous amounts and rechecks the selected office before showing them again. Verified with simulated responses in mobile and desktop browsers. Live availability still depends on service integration and validation.

## G03.9-quote.3 · Saman cost estimates in local review

A local office component separates one-time site setup from the estimated cost of active work. It withholds amounts when the duration, tariff or destination history is inconsistent. Tests used synthetic inputs in English and Persian. The component is awaiting service integration and cannot charge a wallet.

## G03.9-work.2 · Review file issues at the Saman desk

The comparison shows which file needs attention and keeps its error visible while the other file changes. Conflicting price units are flagged before comparison. Users can return to their inputs, review valid changes and download a report. Choosing another file clears the old download. Processing stays in the browser.

## G03.9-desk.1 · Direct access to the three office desks

The English and Persian home pages open on the office floor. Select a desk to see its tools, or use the direct links while the scene loads. The original guided tour remains available. We checked keyboard navigation, reduced motion and touch at two viewport sizes in Chromium and WebKit.

## G03.8-jump.1 · Go straight to office services

Visitors can now open the three desk links directly from the office entrance. The shortcut moves keyboard focus to the service list. Visitors who want to explore can still take the full tour. In local Chrome and WebKit tests with English and Persian layouts, the shortcut reached the service list in under 0.1 seconds, down from about 6.2 seconds. These timings measure the shortcut after the tour is ready.

## G03.8-file.1 · Resume a direct CSV review

In local tests, Saman resumed an interrupted inventory review using a file filled from the shared CSV template. Direct uploads and bot attachments kept separate receipts even when the files were identical. The review preserved leading zeroes, distinguished zero stock from a missing quantity and checked prices in rials and tomans. We used synthetic data. Store updates and billing remain disconnected.

## G03.8-csv.1 · Start with a blank CSV

The sales, pricing and website support desks now share a blank three-column template. Download it from any desk, enter one product per row and choose the price unit in the form. Guidance in Persian and English explains how to preserve leading zeroes. The template contains only column headings and downloads directly from the page.

## G03.8-find.1 · Find a reference in a large comparison

Saman now finds a product reference across all four result groups, even if its row has not been displayed yet. Leading zeroes and digit forms stay distinct. The search runs in the browser, and downloading the full list of confirmed changes still works while viewing a single result. We checked 5,000-row reports in English and Persian on phone and desktop layouts.

## G03.8-preflight.1 · Recheck inventory before acting

Saman can recheck a saved proposal against a newer inventory snapshot without asking for the original report again. Changes to price, quantity or product identity stop the review. The check cannot update a store or authorize a write. We tested the three input paths with synthetic data and an offline transaction simulator.

## G03.8-recovery.1 · Resume an interrupted inventory review

Saman can recover a saved preview after a connection drops. Repeated deliveries reuse the same receipt. If a delivery belongs to another destination, the review stops before saving anything new. We tested interruptions and concurrent requests with synthetic reports and an offline database simulator. This work has not been installed on a live store.

## G03.8-site.1 · Check the source of a stock report

Saman can now preview a report from a previously configured website extractor in local tests. It checks which office and site each saved run belongs to before reusing a result. Inconsistent records stop the preview. Tests used synthetic data and a stand-in for the trusted office record. Live extraction, store updates and billing remain disconnected.

## G03.8-input.1 · Review incoming inventory reports

Saman can now preview changes from an API report or a CSV attachment supplied through a bot. Ambiguous numbers and repeated fields stop the preview. Product references keep their leading zeroes, and an explicit stock count of zero stays distinct from a missing value. Tests used synthetic inputs. This adapter does not connect accounts, update a store or charge a wallet.

## G03.8-tour.2 · Lighter office entrance

The tour uses smaller opening images for phone and desktop layouts. The desk overview and all three file tools remain accessible without navigating the animation. In controlled browser checks, the initial download fell by 38% on phone and 42% on desktop. Connection and rendering speed still affect how soon the tour responds.

## G03.8-tour.1 · Explore the office at your own pace

The office entrance introduces the three tools during a scroll-controlled tour. Visitors can reverse direction, pause or skip to services. The desk overview remains a direct route for returning visitors. The bilingual team directory now places file requirements and links to the working tools first.

## Connector 0.1.4 · Selected product reports

The connector now preserves the product identifier, observation time and content revision for selected records while keeping the familiar three-column CSV. Invalid selections stop the whole read. This package passed isolated tests with simulated store data. A local file alone cannot authorize a store connection.

## G03.8-team.1 · Reference lookup and price review

- Open a desk from the bilingual office or the team directory. The office starts loading the scene module earlier to reduce the wait before a desk is usable.
- Look up one exact reference in a local CSV. Similar references remain separate, and ambiguous entries require review.
- Compare prices in the same unit across two reports. Review large changes and zero prices before taking action. Changing an input clears the previous result.
- File processing stays in the browser. The release preserves the existing website support tool and private office boundary.

## G03.8 · A clearer view of the team

The office now has daylight and evening views, distinct workstations and larger figures on small screens. Touch targets follow the desks as the view changes. Keyboard navigation and the file comparison tool remain available in both languages.

The separate price review engine completed local testing. It prioritizes large increases, reductions and changes involving zero, and keeps missing or conflicting records out of verified differences. A companion reference lookup distinguishes exact matches, ambiguous data and missing references. These two engines are locally tested and await interface integration. Neither reads live inventory or sets store prices.

## G03.7 · Open office and file comparison

A lighter bilingual office opens directly on the team. Select an employee or use the keyboard to focus a desk and open its panel. Website Support now processes the visitor’s own price and stock files locally, separates incomplete and duplicate records, and exports reviewed differences.

- The report work started with a fixed set of eight cases. The public file tool handles user-selected records and rejects incompatible units.
- The integration library checks source and destination revisions before proposing updates. It keeps setup and active-time estimates separate and rejects expired or repeated work. These are local integration checks. They do not charge a wallet or change a store.
- A WordPress connector candidate can export regular prices and tracked quantities for selected products under administrator controls. Installation and store automation remain separate steps.

## 2026-12-22 · G03.6-rad.1 · Check the model before recommending a watch

The Persian and English Sales Advisor preview adds a keyboard-accessible desk with two sample watches. Try a missing source or a delayed reply to see when Rad withholds a recommendation. The examples use fictional data and do not place orders.

## 2026-12-21 · Choose a sample question before starting a trial

The Persian and English sales advisor profiles now show four sample questions. In the local trial office, changing a question or skill clears the previous answer. This keeps an earlier response from appearing under a different question. Trying a sample neither starts a contract nor charges the visitor.

## 2026-12-21 · Review trial costs before choosing a sales advisor

The role pages link to skills and rates in the visitor’s language. The trial office shows the difference between the base rate and the selected options before consent. These examples use simulated activity and do not process payments.

## 2026-12-20 · Recover from a stalled Workspace catalogue request

The catalogue offers an in-place retry when a request times out. Visitors can keep using the tour and sample report while loading.

## 2026-12-20 · Make Workspace catalogue recovery reachable by keyboard

Opening the catalogue after a loading error brings Retry into view and gives it keyboard focus.

## 2026-12-20 · Show when the Workspace catalogue is loading

Visitors can see why employee setup is temporarily unavailable and read the sample report while the catalogue loads.

## 2026-12-20 · Point Workspace visitors to catalogue recovery

The tour guide highlights Retry if catalogue loading fails. After recovery, it points back to employee setup.

## 2026-12-20 · Retry a failed Workspace catalogue load from the tour

The catalogue offers a retry beside the employee directory link. Once the data is ready, visitors can continue setup from the same tour stop.

## 2026-12-19 · Keep the Workspace tour usable when catalogue data is unavailable

The catalogue explains why setup is unavailable and links to the employee list. Visitors can still read the sample report and return to reception.

## 2026-12-19 · Open Store Operations while the Workspace catalogue loads

Visitors can reach the specialist while the catalogue loads. Employee setup becomes available once the role and skills data is ready.

## 2026-12-19 · Close Workspace department and employee details with Escape

Escape closes either disclosure and returns keyboard focus to its heading while the tour stays in place.

## 2026-12-19 · Keep the Workspace entrance reachable by keyboard

When Previous returns to the office entrance, keyboard focus moves to Enter before Previous disappears.

## 2026-12-17 · Keep the Workspace sample report readable when turning pages

The sample report opens with its details collapsed, so its actions fit beside the summary on short screens. Paging back restores the catalogue details and scroll position.

## 2026-12-17 · Size the Workspace drawing buffer once at startup

A preview candidate sets the initial drawing-buffer dimensions and pixel ratio together. It keeps the same target resolution and leaves later resizing and quality controls on their existing paths.

## 2026-12-17 · Prepare the matching Workspace panorama at startup

A preview candidate initializes the scene with the current lighting period, so a daytime visit can skip constructing a dusk panorama that would immediately be replaced. The same panorama assets and day-to-night transition remain in use.

## 2026-12-17 · Reuse calculations when generating the Workspace limestone finish

A local candidate generates the same limestone pixels using precomputed row and column values. The texture keeps its existing resolution, colors and grain.

## 2026-12-17 · Measure Workspace time to the first canvas frame

The local startup check records when the first scene frame is drawn and can capture a browser CPU profile from navigation through that frame. This separates initial scene construction from steady tour timing.

## 2026-12-17 · Connect Workspace frame gaps to browser timing

The local performance check links gaps between animation callbacks to the browser’s long-frame timing when available. That timing can identify which script or part of rendering ran near a stall.

## 2026-12-17 · Recover keyboard focus after a Workspace confirmation fails

If trial confirmation is rejected, the rate check becomes the next keyboard action. A fresh rate and explicit acceptance of its terms are required before trying again.

## 2026-12-17 · Recover keyboard focus after a Workspace rate expires

When an expired rate removes the focused terms control or disables confirmation, focus returns to Check office rate. Focus stays on Back if that button was in use.

## 2026-12-16 · Keep the keyboard path through rate review and terms

When a rate is ready, keyboard focus moves to Continue if the visitor is still on the rate button. The confirmation step then focuses the terms checkbox.

## 2026-12-16 · Continue employee setup with the keyboard

The employee setup sheet moves keyboard focus to the read-access checkbox on Permissions and to Check office rate on Cost. Visitors can reach the required action as soon as the step opens.

## 2026-12-16 · Reveal Raha’s highlighted action inside the report

When a report action is below the visible area, Show me scrolls the report panel to that action. The office camera keeps its position.

## 2026-12-16 · Keep keyboard focus when opening the specialist route

Activating Store specialist from the lobby keeps keyboard focus within the tour. On arrival, visitors can choose Store Operations or continue to the desk if they have already selected it.

## 2026-12-16 · Measure frame timing with the Workspace camera held at reception

The local browser check can keep the camera at reception with the scene still rendering. This gives the scrolling tour a second comparison alongside the blank-page sample.

## 2026-12-16 · Compare Workspace frame delays with a blank page

The local performance check records gaps between browser animation callbacks and measures an equally long blank-page sample. It also reports whether long tasks overlap a gap, so a steady frame-time percentile does not hide isolated stalls.

## 2026-12-16 · Continue from the Workspace tour skip with the keyboard

Skip tour moves keyboard focus to the department choice. When the visitor has already chosen Store Operations, focus goes to the action that leads to the specialist’s desk.

## 2026-12-16 · Focus the Workspace report when turning pages by keyboard

Opening the report with the tour’s page controls moves keyboard focus to the report summary. Visitors who move focus during the camera trip keep the control they chose.

## 2026-12-16 · Keep Workspace report controls visible in compact portrait

At 320×568, the sample report gives the action row enough height for the full controls. The summary stays with the actions and the buttons keep their touch targets.

## 2026-12-16 · Fit Workspace report controls on narrower landscape screens

The report card uses tighter vertical spacing and a shorter Employee details label. Continue setup, Employee details and Return to Raha fit fully in the tested 568×320 layout.

## 2026-12-16 · Make the next Workspace report action easier to find

The sample report places the main action beside its summary and groups the employee details and return controls below it. Page navigation uses a quieter style and stays together on mobile.

## 2026-12-16 · Check retained memory after repeated Workspace report visits

The local browser check repeats the report and setup flow, then samples retained JavaScript heap and DOM counts between groups of trips. Collection runs outside frame timing so that ordinary interaction and retained memory can be assessed separately.

## 2026-12-16 · Measure Workspace startup and repeated tour trips separately

The local browser check records startup and the camera trips to the catalogue, report and reception separately. It captures frame timing and memory samples across four trips so that first-load delays can be compared with the tour itself.

## 2026-12-16 · Keep Raha’s instructions available to assistive technology

The guide exposes its current instruction while the guide panel is closed. The instruction follows the highlighted step through departments, catalogue, setup and the sample report.

## 2026-12-16 · Open the Workspace report at the summary

The sample report opens at the top, even after visitors scroll through catalogue details. The report panel remains independently scrollable after it opens.

## 2026-12-16 · Close Workspace tour panels with Escape

Press Escape from inside Quick office access, Raha’s guide or Settings to close that panel. Keyboard focus returns to the panel’s heading so the visitor can continue through the tour.

## 2026-12-16 · Open Workspace shortcuts beside the tour

On short landscape screens, the expanded office shortcuts stay beside the department and report panels. Visitors can keep the shortcuts open while using the tour controls.

## 2026-12-16 · Continue to the selected Workspace department

When visitors return to the department stop with Store Operations selected, the tour and Raha’s guide point to the specialist’s desk. New visitors still choose a department before continuing.

## 2026-12-16 · Keep the Workspace camera moving while using Tab

Tab and Shift+Tab move keyboard focus while the camera continues toward the selected stop. The guide respects the control the visitor moves to during the trip.

## 2026-12-16 · Resume the Workspace tour after using settings

Visitors can open the controls while the camera is paused and resume toward the original destination. Changing graphics settings or reading the guide keeps the camera on its paused view.

## 2026-12-16 · Keep the Workspace tour on the report while scrolling

Scrolling past the end of the report panel keeps the current tour stop in view. Scrolling over the scene still moves the tour. Local landscape browser tests also covered the department and report actions in the 3D and still views.

## 2026-12-16 · Follow the Workspace guide with the keyboard

Starting Raha’s guide with the keyboard moves focus to the department choice when the camera arrives. Show me focuses the highlighted action at the current stop. Visitors can also move focus during travel and keep their new position.

## 2026-12-16 · Move keyboard focus to the Workspace sample report

Opening the sample report from setup with the keyboard now focuses the report summary. Visitors can read the sample, continue setup or return to reception using the keyboard. Local Chromium and WebKit checks covered Persian and English in the 3D and still views.

## 2026-12-16 · Keep the Workspace tour usable in short landscape windows

The department and catalogue panels sit beside the shortcuts in short landscape layouts. Visitors can select a department, open the sample report and return to setup or reception without a shortcut covering the action. Local Chromium and WebKit checks used landscape mobile emulation.

## 2026-12-16 · Stay at the same tour stop when switching languages

Switching between Persian and English keeps the visitor at the same public Workspace stop and retains the selected department. Local Chromium and WebKit tests covered both switch directions in the 3D and still views, including returning from the sample report.

## 2026-12-16 · Keep keyboard focus on the next Workspace action

Keyboard focus now follows the Workspace tour from reception to department selection, catalogue entry and the skill picker. The sequence works in both the 3D and still views and was checked locally in Chromium and WebKit.

## 2026-12-16 · Use the guided Workspace tour without WebGL

When the 3D view cannot start, the still view now keeps the guide, catalogue, sample report and trial setup available. Visitors can continue with touch or keyboard. Local Chrome and WebKit tests covered the report return and the isolated trial-to-desk path.

## 2026-12-16 · Keep the Workspace tour on course after WebGL recovery

If WebGL temporarily becomes unavailable, the tour keeps its current destination. Once graphics return, an active tour continues and a paused tour waits for Resume. Local Chromium tests exercised context loss and recovery in desktop and emulated mobile layouts.

## 2026-12-16 · Keep the tour destination when reduced motion is enabled

Enabling reduced motion during camera travel takes the visitor directly to the selected stop. A paused camera keeps its position and moves only when the visitor resumes. Local Chrome and WebKit tests verified the preference change in both states.

## 2026-12-16 · Workspace camera travel resumes after switching tabs

The public tour continues toward the same destination when visitors return after switching tabs. A deliberately paused tour stays paused and keeps its destination until visitors resume. Local Chrome and WebKit tests checked both paths with simulated browser lifecycle events.

## 2026-12-16 · Workspace lighting follows the local clock

The public 3D tour now switches to its daylight preset at 06:00 and its evening preset at 18:00 while the tour stays open. Returning to a backgrounded tab applies the current preset without restarting the tour. Local Chrome and WebKit tests verified both transitions.

## 2026-12-16 · Read the Workspace report without opening employee details

The sample report shows the counts for prior records, matches and unknowns directly in the tour. The summary uses the same synthetic data as the 3D report and explains that an unknown result does not mean an item is out of stock. Local Chrome and WebKit tests verified the Persian and English layouts.

## 2026-12-16 · Resume Workspace setup from the sample report

Visitors who open the sample report from setup can use Continue setup to return to the same step and keep their selected skills. The guide highlights the continuation, and visitors can still return to reception. The flow passed local Chrome and WebKit checks in Persian and English.

## 2026-12-16 · Browser Back resumes the Workspace catalogue

After opening the desk for an accepted trial, visitors can use Browser Back to return to the same catalogue stop and reopen the desk without starting the acceptance steps again. Local Chrome and WebKit checks covered desktop and emulated touch, with reduced motion enabled for the touch return.

## 2026-12-16 · Open the employee desk after accepting a trial

The Workspace confirmation link now opens the accepted employee’s desk even if the visitor last used another office panel. Local Chrome and WebKit tests followed the link, verified the same trial order and checked that opening the desk did not start work or create another grant.

## 2026-12-16 · Expired trial estimates require a fresh check

Workspace keeps a valid quote visible when visitors go back. When the quote expires, the cost step asks for a fresh rate and the visitor must confirm the terms again. Local Chrome and WebKit tests verified the expiry boundary and recorded one trial grant only after a fresh quote and explicit consent.

## 2026-12-16 · Trial estimate stays visible when going back

Returning from the Workspace confirmation step now restores the current hourly rate, ten-minute estimate and validity time. Checking the rate again replaces the earlier summary. The local browser tests preserve the separate terms confirmation and verify one trial grant per run.

## 2026-12-16 · Trial quote and consent checks in two browser engines

Verified the Workspace catalogue’s itemized trial estimate and explicit consent flow in Chrome and Playwright WebKit. Each local run displayed the fixture-backed hourly rate and estimate, then created one trial grant after confirmation. The rehearsal used a disposable backend and local HTTPS; it activated no live charge or customer account.

## 2026-12-16 · WebKit checks for the Workspace preview

Ran the bilingual Workspace tour, sample report and return to reception in Chrome and Playwright WebKit on desktop and mobile-sized viewports. The checks preserved the chosen department and skills, confirmed unavailable roles stayed disabled, and blocked requests outside the local fixture. Safari on a physical device remains unverified.

## 2026-12-16 · Workspace tour resumes after a resize

Changing the viewport height or rotating an emulated phone preserves the tour’s current position and destination, including while paused. The visitor can resume to the intended stop, and direct navigation remains available. Verified in the Persian and English Chrome preview on desktop and emulated mobile.

## 2026-12-16 · Repeatable Workspace preview assets

Fixed the browser settings used to generate the preview’s still images. Three local builds produced the same 31 files byte for byte. The interactive 3D scene was unchanged, and the fallback entrance passed in Persian and English with WebGL disabled.

## 2026-12-16 · Reconciled Workspace review candidate

Verified the bilingual 3D report journey alongside the existing trial quote breakdown on the role pages in one pinned review candidate. The quote examples use the shared trial rules, and unavailable roles retain disabled hiring controls. Public tour validation ran locally in Chrome desktop and mobile emulation.

## 2026-12-16 · Workspace tour and profile compatibility

Verified that the bilingual office tour, sample report and return to reception work with the updated team profile pages in the same preview build. The pricing analyst is labeled Coming soon and its profile offers no active hiring control. The checks ran locally in Chrome desktop and mobile emulation.

## 2026-12-15 · Workspace frame timing diagnostics

Extended the preview benchmark to distinguish the first observed scroll and active rendered frame from the longest frame interval. Three paired local Chrome mobile-emulation runs kept 95th-percentile intervals at 16.7–16.8 ms. Worst intervals varied across runs. The measurements guide further profiling and do not establish performance on a physical phone.

## 2026-12-15 · Sample report and return to reception

The Workspace preview candidate lets visitors open the fictional inventory report directly from the specialist's setup sheet and return to the reception advisor in the same room. Reopening the catalogue preserves their selected department and skills. The flow was verified in Persian and English using Chrome desktop and mobile emulation and is pending integration.

## 2026-12-15 · Guided 3D Workspace preview candidate

The bilingual Workspace guide now highlights the control visitors can actually use at each step, from the department button to the specialist's catalogue and skill picker. Visitors can skip guidance, retrace the tour, and reopen the catalogue while keeping their choices. The guidance uses a steady highlight and works with reduced motion.

Validated locally in English and Persian with desktop Chrome and mobile emulation. This is a review candidate pending integration.

## 2026-12-15 · Integrated graphics and protected office preview

Integrated the reviewed interactive entrance, standing characters, department selection, continuous camera movement, 3D catalogue and local-time lighting into the existing preview. Persian public and private surfaces use the supplied IRANYekan font; English retains a Latin fallback. The existing budget controls, durable trial data and restricted office remain intact. The catalogue still distinguishes the one available trial route from future departments.

Fifty-five focused checks, four protected interface contexts and two isolated catalogue-to-backend journeys passed. A sequential M1/Chrome measurement remained near 60 rendered frames per second; p95 frame time changed from 16.7 to 16.8 ms, so no performance improvement is claimed. Mobile evidence uses browser emulation. Central identity has a tested, fail-closed client adapter but still lacks an operational issuer and independent model-gateway registration. No real identity verification or paid AI response is claimed. Publication retains the previous releases and a target-host database backup. No background development was enabled.

## 2026-12-14 · Durable scoped USD controls

Added persistent, versioned USD test settings to the existing protected office. Reused the provider reservation and audit ledger, with exact micro-dollar accounting, shared task/day/month ceilings, unknown-result holds and explicit pause. A concurrent two-request test admitted only one 7-cent reserve against 10 cents available. Forty focused checks and four protected layouts passed, including service restart and fresh-session recovery. Real identity and an independently scoped model gateway remain blocked; the visible reply and usage are explicitly synthetic. Existing graphics and commercial services are unchanged. No paid model calls or background development were enabled.

## 2026-12-14 · Office navigation and connection readiness

Added collapsible shortcuts from the existing 3D entrance to authenticated office panels. Added a bilingual configuration-proposal form with zero default budgets, explicit blocked prerequisites and a read-only check of the current source classification. The form does not apply settings or enable a provider. Twenty-nine focused checks and four protected UI contexts passed; existing trial hiring, reports and pause remain available. No new graphics delivery, live customer connector, model spending or background work is claimed.

## 2026-12-14 · Manual trial inspection

Exposed the existing authenticated historical inspection, case proof and pause controls in the owner preview. Two isolated backend UI flows and 26 existing shop tests passed. Real-customer connectors and live model activation remain blocked. No external messages or new background work were enabled.

## 2026-12-14 · Trial skill selection

Added the first public office-to-catalogue skill selection route, with versioned trial quotes from the existing private service and explicit confirmation. Added visual quality choices and a scripted guide. Two isolated backend-grant UI flows and eight live interface contexts passed. Frame rate remained near the observed 30 Hz browser clock; 60 FPS is unconfirmed. Natural standing animation and additional department routes remain open.

## 2026-12-14 · Reversible 3D entrance

Published the reviewed five-stage Workspace entrance with sliding doors, a lobby, Raha and the first specialist. Retained the existing private office and role catalogue. Checked Persian and English, mobile and desktop layouts, reduced motion and fallback. Eight live browser contexts passed. The prior static release was restored and re-promoted during rollback verification. Backend and customer access were not redeployed. Phone tests used emulation.

## 2026-12-14 · Owner preview

Published a bilingual owner preview with the existing animated room and a role catalogue. The public introduction and private office have separate access checks. Synthetic office data and reports now survive a service restart. Target-host backup and restore checks and eight browser contexts passed. Physical-phone acceptance and commercial activation remain open. No real customer messages or financial actions are enabled.

# Changes

## 2026-12-14

### Workspace 0.6.37 preview

- Keep your place in the offline catalogue when turning a phone or resizing the window. Verified in desktop Chrome and mobile emulation.

- Walk through a fictional store review in English or Persian. Return to the same advisor with an editable note or decline.
- Keep the report readable when 3D graphics are unavailable. Checked locally on desktop and in mobile emulation.

### Workspace 0.6.36 preview

- Compare up to two different gifts with shipping included. Each item has its own total.
- Review a specific option in Persian or English and keep the original budget unit.
- Unknown shipping leaves prices provisional and selection unavailable. This local exercise creates no order.

### Workspace 0.6.35 preview

- Try shipping estimates in the local Persian and English gift exercises without entering an address.
- See whether both the fee and total fit the chosen limits. Missing rates remain unresolved.
- A changed estimate requires a fresh decision. The exercise does not send requests or place orders.

### Workspace 0.6.34 preview

- Check whether a first-purchase benefit can be combined with a published discount on the selected item.
- Try the guest and sample account paths. An individual check needs separate permission. Refreshing hides the answer.
- The Persian and English exercises preserve the price and spending limit. No coupon or order is created.

### Workspace 0.6.33 preview

- Verify the current price and published discount for one selected gift. The practice shop hides expired discount evidence on refresh.
- Preview a proposed total or requested reduction and clarify the currency unit without changing the original budget.
- Allow a single review in the same practice conversation or decline. A change to the quote requires a fresh decision. No messages, orders or payments are created.

### Workspace 0.6.32 preview

- Ask how much two sample gifts differ in price. Check their weights and see the evidence for each item in Persian or English.
- Select either price for review or exclude an item. Refreshing returns to the current comparison while it is active.
- This local preview uses fictional products. The exercise creates no order and takes no payment.

### Workspace 0.6.31 preview

- Compare the price, weight and strap or binding of two fictional gifts in Persian and English.
- Rule out a particular item or a material. The desk remembers your choice while you clarify a budget and explains when neither item fits.
- Try both priorities and review the sample evidence. The local exercise creates no order or charge.

### Workspace 0.6.30 preview

- Choose a watch or book in a bilingual practice shop and see how a stock change affects that exact item.
- Allow one check of the remaining option, set a strict price limit or decline. Reloading preserves the pending question without extending its deadline.
- The exercise uses fictional items and leaves stock unchanged. It never places an order or sends a reminder.

### Workspace 0.6.29 preview

- Compare two sample gifts by weight and size in Persian and English. See the measurements first and decide which matters more.
- Keep the order of the pair and remember an excluded item when the budget changes. An uncertain measurement leaves that choice open.
- Explore the local exercise with fictional watches or books. No purchase or message is sent.

### Workspace 0.6.28 preview

- Separate gift requirements from earlier personal preferences. The practice shop keeps the new budget when the shopper returns.
- Show why a particular item qualifies. An unclear amount pauses the suggestion until the shopper selects a unit.
- Closing the selection also clears the result in a second tab. The exercise uses sample watches and books and creates no purchase.

### Workspace 0.6.27 preview

- Keep a shopper's previous limit while they clarify a short amount. A correction in one tab takes precedence over a delayed answer from another.
- Recheck the same sample item after the shopper changes a strap preference. If the strap does not match, the practice shop explains why it cannot suggest that item.
- The bilingual exercise uses fictional data. It places no orders.

### Workspace 0.6.26 preview

- Ask for one-time permission before checking a fictional purchase. Offer a product code field when the shopper wants to skip this step.
- Let the shopper revise the budget for an alternative without losing the original comparison.
- Clear the suggestion across two browser tabs when the shopper revokes access. This local exercise uses fictional data and places no orders.

### Workspace 0.6.25 preview

- Keep a shopper's picture order across a reload and show the model code beside each local illustration.
- Ask which item the shopper means when the name matches two variants. Keep the original suggestion unchanged.
- Check time limits and delayed selections in two tabs using sample data.

### Workspace 0.6.24 preview

- Recheck the selected item after a pause. An unavailable price stays unknown.
- Try a simulated price drop in Persian or English with a separate, revocable choice. The example sends no messages and leaves the shop unchanged.
- Test delayed actions across two tabs so an old result no longer obscures a withdrawal or return.

### Workspace 0.6.23 preview

- Compare two watch case diameters or two book heights in a common unit. Explain why a wrist measurement cannot answer a question about case size.
- Keep the shop's sample evidence beside each confirmed detail. Leave a missing or disputed term open for clarification.
- Preserve the original selection when checking a different example. Both practice shops use fictional data.

### Workspace 0.6.22 preview

- Compare a gift with a lower-priced option while keeping the original selection. Shoppers can see the first price, refreshed price and deadline together.
- Show when an item could be ready and flag missing or late delivery estimates. The local sample uses fictional shops and places no orders.

### Workspace 0.6.21 preview

- Let shoppers save their preferred level of detail for up to ten minutes, change it or forget it. The choice stays separate from a gift search.
- Keep price-only answers short and make the controls usable with a keyboard or touch. The local exercise uses synthetic products.

### Workspace 0.6.20 preview

- Separate a viewed item from an earlier recommendation. Shoppers can see the time of a sample visit and when its price was checked.
- Let shoppers revoke access and start a fresh gift search. The bilingual local exercise covers narrow and desktop screens using sample data.

### Workspace 0.6.19 preview

- Ask for the missing currency or full model code before updating a practice comparison. Shoppers can check the amount and revise their choice.
- Keep the previous result when a draft is cancelled or another tab pauses the conversation. These examples use synthetic data.

### Workspace 0.6.18 preview

- Separate a payment report from confirmation so a shopper can ask a follow-up without repeating a payment.
- Let reviewers practise asking for chat support, withdrawing a request and returning control to the assistant. The local walkthrough covers both languages on narrow and wide layouts. No real payment or staff conversation takes place.

### Workspace 0.6.17 preview

- Keep a suggested item distinct from the last price viewed. Show the code, rechecked price and time limit so shoppers know what they are reviewing.
- In the local practice office, a late confirmation prompts a fresh check. Tested Persian and English layouts with simulated products, touch and desktop input, including a pause from a second tab.

### Workspace 0.6.16 preview

- Keep the order of two sample models while comparing prices. A shopper can correct a code without losing the distinction between similar variants.
- Show both budget units and offer a price-only response. Tested with simulated watch and book catalogues in English and Persian across light and dark desktop and mobile layouts.

### Workspace 0.6.15 preview

- The practice desk now distinguishes a missing receipt from a late answer that no longer has permission. This helps reviewers check a handoff without repeating a request.
- Exercised the flow in Persian and English in light and dark desktop and mobile layouts. Checks used simulated conversations and a local preview.

### Workspace 0.6.14 preview

- Made the room easier to use when drawing slows down. Visual effects scale back in stages, and text controls stay available.
- Checked the local preview in Persian and English, in light and dark themes. Verified that returning to the room preserves the viewing angle during the same visit and does not send another request.

### Workspace 0.6.13 preview

- Added a practice follow-up with explicit permission, editing and withdrawal. A receipt check lets the reviewer resolve a missing reply without repeating the request.
- Tested the local preview in Persian and English with desktop and simulated phone input. Expired permission stays inactive after recovery. Conflicting receipts require review.

### Workspace 0.6.12 preview

- Keep an unsent question in the current visit so reviewers can look at a desk before finishing their request.
- Improved room interaction during resizing. Checked the bilingual flow locally with mouse and simulated touch in both themes.

### Workspace 0.6.11 preview

- Improved desk motion and checked that a tap during a view change cannot open the previous case.
- Added a bilingual comparison with two sample illustrations and revised preferences. Older replies stay paused after a human handoff. Tested locally with fictional examples. External access and phone verification remain pending.

### Workspace 0.6.10 preview

Added an inventory comparison to the office. Two lists of the same size can contain different items. The report now shows exactly which items need review and keeps incomplete data from being mistaken for a stock change. Tested locally with synthetic records in light and dark themes on desktop and phone-sized browser windows.

### Workspace 0.6.9 preview

Tested a private review flow on desktop and phone-sized browser windows. The office follows local time and remembers a lighter display option. Returning from a receipt keeps the report filter. In the sales exercise, a human can take over, and a revised budget stays private until the shopper shares it. All checks used synthetic data on a local test host.

### Workspace 0.6.8 preview

Added a shared-contact rehearsal in Persian and English. Reviewers can see the effect of a decision before confirming it. The member can check a receipt while the purchase history and credit stay private. Tested with synthetic records in separate browser sessions.

## 2026-12-13

### Workspace 0.6.7 preview

Connected the first interactive room to the local bilingual office. Reviewers can move closer to the desk, switch lighting and return from a receipt without losing their place. A pending pause stays visible even if graphics restart. The preview uses sample data and starts in the previous layout.

### Workspace 0.6.6 preview

Added an optional desk view for the local Persian and English previews. Reviewers can check the hourly rate, open an authorized report, pause monitoring and read the matching receipt. Expired access clears the previous view. The switch starts off and preserves the existing layout for other visitors.

The local membership exercise now covers shared or reassigned contact numbers. Reviewers can see the review status and withdraw permissions while earlier purchase details stay hidden.

### Workspace 0.6.5 preview

Added a bilingual exercise for gift expiry at the Persian year boundary. A reserved amount returns to its original balance before the eligible remainder expires. Reviewers can repeat the check and compare the receipt.

Checked partial use, interruptions, repeated requests, isolation and both themes at mobile and desktop widths. The sample runs locally with synthetic balances. No real funds changed hands.

### Workspace 0.6.4 preview

The local Club preview now compares a temporary balance with the original and shows the result after rollback. A fictional example introduces a one-rial difference to demonstrate when a transfer should stop.

Checked repeated requests, interrupted saves, recovery and desktop and mobile layouts in both themes. All test records were synthetic. Live transfers remain outside this preview.

### Workspace 0.6.3 preview

A bilingual exercise follows one fictional purchase across a branch and a web shop. Repeated receipts keep a single reward. A separate example shows how an amount discrepancy puts the case on hold for review.

Checked simultaneous and repeated submissions, interrupted writes, recovery and a return. Desktop and mobile layouts were exercised in light and dark themes in Chrome. The examples use synthetic data only.

### Workspace 0.6.2 preview

Linked a sample lead to its follow-up in two independent trial offices. Each office keeps its own evidence even when the incoming number matches. An open draft stays with the manager until an explicit handover.

Checked repeated delivery, interrupted writes and recovery. The Persian and English views were exercised in light and dark themes at desktop and mobile widths in Chrome. This review used synthetic records and an offline source.

### Workspace 0.6.1 preview

Made referral promises and follow-up assignments easier to verify. Two competing invitations and a subsequent change of terms now have repeatable fictional examples. The trial also shows how repeated lead receipts and overlapping requests from a person and an assistant resolve to one task.

Local checks covered concurrent actions, permissions, desktop and mobile layouts in both themes. A separate routing exercise distributed 40 synthetic leads evenly between two eligible operators. Live customer routing remains outside this preview.

### Workspace 0.6.0 preview

Added a bilingual referral and follow-up walkthrough with fictional accounts. The credit view explains how a return affects an unused gift and flags previously used credit for review. A human operator can take over a draft without sending a duplicate message.

Local tests covered concurrent confirmations, reconnection, consent withdrawal, mobile-sized and desktop layouts in both themes and independent account access. The call walkthrough uses a simulator. No real payment, call, message or production rollout was involved.

### Workspace 0.5.0 preview

Added a sales and support trial alongside the team advisor. A shop can compare skill costs and test evidence-based answers before activating the sample channel. A quality dashboard helps reviewers spot missing information and follow a correction through testing.

A controlled example reproduced a stale price and confirmed that the corrected answer uses the price in effect when the question was asked. Checks covered independent trial accounts, repeated actions, both color schemes and mobile-sized and desktop layouts. The trial uses synthetic shop data. Live channel activation and production use remain outside this release.

### Workspace 0.4.0 preview

Guided intake can now reuse an existing desk, suggest a skill upgrade or explain a gap. The Persian and English trials show a shift estimate and an optional spending limit before a sample order. Short-lived quotes, separate installation and read decisions, and a manager plan make the first task easier to review.

Checks covered duplicate actions, expiry, a changed source, credit limits and distinct book editions. Browser tests exercised both color schemes, mobile-sized views and a text path without 3D rendering. The advisor uses rules in this local release. Live accounts, paid services and commercial availability remain outside the preview.

### Workspace 0.3.0 preview

A support specialist can now be configured with price monitoring, stock monitoring and a manager summary. The preview shows the rate change, terms and estimated shift cost together. The resulting desk opens a read-only history so a reviewer can investigate an earlier change without repeating the original action.

The team tested two distinct demo accounts, repeated checkout, changes from different tabs, expired access and incomplete reports. Browser checks included keyboard and touch interactions in both color schemes. The notice flow is simulated. The preview makes no real charge or outbound delivery.

### Workspace 0.2.0 preview

A writer’s notebook now opens a case that keeps its draft, editorial decision and sample cost together. The office remembers the previous view after a return. A simulated lost response stays unresolved until the destination can be checked, so a reviewer can distinguish a draft from publication.

A two-office overview and practice credit review demonstrate how duplicate approvals can be handled. Tests covered repeated actions, returning after a restart, switching views while disconnected, and light and dark browser layouts with touch and keyboard input. This is a local demonstration with fictional records. No real funds, publication, customer access or measured business outcomes are involved.

### Search opportunity preview

Added a review preview for search opportunities in A2 Workspace. A local report groups evidence by page and search term, filters incomplete inputs and flags gaps in catalog coverage. The office uses fictional data so the team can practice revision and approval without exposing search records.

Local Chrome checks covered mobile and desktop layouts in both color schemes, keyboard interaction, reduced motion and a fallback without WebGL. Separate report checks covered duplicate records, missing metrics and site boundaries. No production publishing, model usage or measured ranking or sales outcome is claimed.

## 2026-11-11

Expanded the editorial seed map for 15 priority watch brands, separating category shopping intent from article topics. Follow-up copy updates on five category pages cover model comparison, women's selection, authenticity checks, service questions and product-specific specifications. Existing articles are linked where they answer a separate question. The text avoids unsupported dealer, warranty and origin claims.

The five live pages were checked for response, canonical output, a single main heading and rendered copy. Each changed area was inspected at mobile and desktop widths in light and dark themes; linked pages, keyboard focus and product listings were also checked. Backups and guarded restoration checks are available. Fresh Search Console data was unavailable during this update, so the seed map uses the most recent accessible export and does not claim ranking or sales gains.

Updated descriptions for 15 priority watch-brand categories and seven related articles. Added seven relevant category-to-article links, corrected a duplicate article heading, and replaced an unsupported dealer claim with guidance to check each product's documents and terms.

The update used current-state checks and backups. All 22 affected public URLs were checked for response, metadata and canonical output. The linked category, corrected brand copy and comparison article were inspected at mobile and desktop widths in light and dark themes. The touched text uses the site's shared color tokens. Search rankings and sales impact have not yet been measured.

## 2026-10-27

Publish the implementation overview and the checks completed for the private source baseline. Keep deployment status and untested runtime behavior explicit.
