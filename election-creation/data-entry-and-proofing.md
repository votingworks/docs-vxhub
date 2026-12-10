# Data Entry and Proofing

## From State Election Files

VxHub can parse various state election file formats. Use the `Load Election` button to upload a state election file and bootstrap election creation. Small edits can be made on top the loaded election using the same interface for election creation from scratch, described below.

<div><figure><img src="../.gitbook/assets/vxhub-elections-empty.png" alt="The Elections screen with no elections yet, showing the Create Election and Load Election buttons" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-elections-load-election.png" alt="The Load Election dialog with a Select Election File button" width="375"><figcaption></figcaption></figure></div>

## From Scratch

Use the `Create Election` button to create a new election from scratch.

### Election Info

This screen allows you to view and edit basic election info. This includes the election title, date, type (general vs. primary), state name, jurisdiction name, seal, and languages. State name and jurisdiction name will be auto-populated given your account but can be edited.

<div><figure><img src="../.gitbook/assets/vxhub-election-info-editing.png" alt="The Election Info screen in editing, with the title, date, type, state, jurisdiction, seal, and ballot languages" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-election-info.png" alt="The Election Info screen after saving, with an Edit button" width="375"><figcaption></figcaption></figure></div>

### Districts

This screen allows you to view and edit districts.

<div><figure><img src="../.gitbook/assets/vxhub-districts-editing.png" alt="The Districts screen in editing, with a text box and a delete button for each district" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-districts.png" alt="The Districts screen listing the districts, with an Edit Districts button" width="375"><figcaption></figcaption></figure></div>

### Precincts

This screen allows you to view and edit precincts and precinct splits.

<div><figure><img src="../.gitbook/assets/vxhub-precincts-add-precinct.png" alt="The Add Precinct form with a name and a checkbox for each district" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-precincts-add-precinct-splits.png" alt="The Add Precinct form with two splits, each with its own name and districts" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-precincts-splits.png" alt="The Precincts screen showing a saved precinct with two splits" width="375"><figcaption></figcaption></figure></div>

### Parties

This screen allows you to view and edit parties.

<div><figure><img src="../.gitbook/assets/vxhub-parties-editing.png" alt="The Parties screen in editing, with a full name, short name, and abbreviation for each party" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-parties.png" alt="The Parties screen listing the parties, with an Edit Parties button" width="375"><figcaption></figcaption></figure></div>

### Contests

This screen allows you to view and edit contests. This includes candidate contests and ballot measures.

_Candidate Contests_

<div><figure><img src="../.gitbook/assets/vxhub-contests-candidate-contest-editing.png" alt="A candidate contest in editing, with its title, district, seats, term, and candidates" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-contests-candidate-contest.png" alt="The Contests screen showing a saved candidate contest" width="375"><figcaption></figcaption></figure></div>

_Ballot Measures —_ We support rich text for ballot measures, i.e., bolding, italicizing, underlining, strikethroughs, lists, images, and tables.

<div><figure><img src="../.gitbook/assets/vxhub-contests-ballot-measure-editing.png" alt="A ballot measure in editing, with a rich text description and its options" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-contests-ballot-measure.png" alt="The Contests screen showing a saved ballot measure" width="375"><figcaption></figcaption></figure></div>

Contests can be reordered using the `Reorder Contests` button.

<div><figure><img src="../.gitbook/assets/vxhub-contests-reordering.png" alt="The Contests screen while reordering, with up and down arrows beside each contest" width="375"><figcaption></figcaption></figure></div>

## Proofing

### Ballot Proofing

Ballots can be previewed and proofed on a per ballot style basis as you complete data entry.

<figure><img src="../.gitbook/assets/vxhub-proof-ballots.png" alt="The Proof Ballots screen listing each ballot style with a View Ballot button" width="563"><figcaption></figcaption></figure>

Simply select a ballot style and a preview will be generated on the fly. Ballots are generated in accordance with your state's ballot template rules.

<figure><img src="../.gitbook/assets/vxhub-proof-ballots-view-ballot.png" alt="A ballot preview marked PROOF, with ballot type and tabulation mode options beside it" width="563"><figcaption></figcaption></figure>

You can use these previews to inform whether paper size and content density should be changed to keep sheet count to a minimum. The compact option decreases spacing and font size as allowed by your state's ballot template rules.

<figure><img src="../.gitbook/assets/vxhub-proof-ballots-layout-editing.png" alt="The Ballot Layout tab with the paper size and density options" width="563"><figcaption></figcaption></figure>

### Audio Proofing

To proof audio for ballot marking devices, VxHub exposes in-context audio controls for every text field.

<div><figure><img src="../.gitbook/assets/vxhub-contests-candidate-audio-tooltip.png" alt="A saved contest with the Preview/Edit Audio tooltip on the speaker button beside a candidate" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-contests-candidate-audio.png" alt="The audio panel for a candidate's name" width="375"><figcaption></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/vxhub-precincts-audio.png" alt="The audio panel for a precinct's name" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-parties-audio.png" alt="The audio panel for a party's full name" width="375"><figcaption></figcaption></figure></div>

We generate high-quality default audio clips using Google Cloud speech synthesis but allow overriding, by either entering in alternate text to submit to Google Cloud speech synthesis or uploading a custom audio file.

In the example below, we're using the alternate text method. In this case, the UI will display "Adam Cramer and Greg Vuocolo" but the BMD will read out "Adam Cramer and Greg Vwo-COE-low."

<figure><img src="../.gitbook/assets/vxhub-contests-candidate-audio-edited.png" alt="A candidate's audio panel with the text changed to a phonetic spelling" width="563"><figcaption></figcaption></figure>

### Finalizing Ballots

Once ballot and audio proofing is complete, you can finalize your ballot. This will lock the UI down, preventing additional edits, and notify VotingWorks that your ballot is ready for review.

<div><figure><img src="../.gitbook/assets/vxhub-proof-ballots-finalize-ballots.png" alt="The Finalize Ballots confirmation dialog" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxhub-proof-ballots-finalized.png" alt="The Proof Ballots screen showing Ballots Finalized" width="375"><figcaption></figcaption></figure></div>
