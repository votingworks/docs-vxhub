# Data Entry and Proofing

## From State Election Files

VxHub can parse various state election file formats. Use the `Load Election` button to upload a state election file and bootstrap election creation. Small edits can be made on top the loaded election using the same interface for election creation from scratch, described below.

<div><figure><img src="../.gitbook/assets/03-load-election.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/04-load-election.png" alt=""><figcaption></figcaption></figure></div>

## From Scratch

Use the `Create Election` button to create a new election from scratch.

### Election Info

This screen allows you to view and edit basic election info. This includes the election title, date, type (general vs. primary), state name, jurisdiction name, seal, and languages. State name and jurisdiction name will be auto-populated given your account but can be edited.

<div><figure><img src="../.gitbook/assets/05-election-info.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/05-election-info-2.png" alt=""><figcaption></figcaption></figure></div>

### Districts

This screen allows you to view and edit districts.

<div><figure><img src="../.gitbook/assets/06-districts.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/06-districts-2.png" alt=""><figcaption></figcaption></figure></div>

### Precincts

This screen allows you to view and edit precincts and precinct splits.

<div><figure><img src="../.gitbook/assets/07-precincts.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/08-precinct-splits.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/07-precincts-2.png" alt=""><figcaption></figcaption></figure></div>

### Parties

This screen allows you to view and edit parties.

<div><figure><img src="../.gitbook/assets/09-parties.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/09-parties-2.png" alt=""><figcaption></figcaption></figure></div>

### Contests

This screen allows you to view and edit contests. This includes candidate contests and ballot measures.

_Candidate Contests_

<div><figure><img src="../.gitbook/assets/11-contests.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/12-contests.png" alt=""><figcaption></figcaption></figure></div>

_Ballot Measures —_ We support rich text for ballot measures, i.e., bolding, italicizing, underlining, strikethroughs, lists, images, and tables.

<div><figure><img src="../.gitbook/assets/13-contests.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/14-contests.png" alt=""><figcaption></figcaption></figure></div>

Contests can be reordered using the `Reorder Contests` button.

<div><figure><img src="../.gitbook/assets/15-contest-reorder.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/16-contest-reorder.png" alt=""><figcaption></figcaption></figure></div>

## Proofing

### Ballot Proofing

Ballots can be previewed and proofed on a per ballot style basis as you complete data entry.

<figure><img src="../.gitbook/assets/17-proofing.png" alt="" width="563"><figcaption></figcaption></figure>

Simply select a ballot style and a preview will be generated on the fly. Ballots are generated in accordance with your state's ballot template rules.

<figure><img src="../.gitbook/assets/18-proofing.png" alt="" width="563"><figcaption></figcaption></figure>

You can use these previews to inform whether paper size and content density should be changed to keep sheet count to a minimum. The compact option decreases spacing and font size as allowed by your state's ballot template rules.

<figure><img src="../.gitbook/assets/19-layout.png" alt="" width="563"><figcaption></figcaption></figure>

### Audio Proofing

To proof audio for ballot marking devices, VxHub exposes in-context audio controls for every text field.

<div><figure><img src="../.gitbook/assets/26-audio.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/25-audio.png" alt=""><figcaption></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/24-audio.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/23-audio.png" alt=""><figcaption></figcaption></figure></div>

We generate high-quality default audio clips using Google Cloud speech synthesis but allow overriding, by either entering in alternate text to submit to Google Cloud speech synthesis or uploading a custom audio file.

In the example below, we're using the alternate text method. In this case, the UI will display "U.S." but the BMD will read out "United States of America."

<figure><img src="../.gitbook/assets/22-audio.png" alt="" width="563"><figcaption></figcaption></figure>

### Finalizing Ballots

Once ballot and audio proofing is complete, you can finalize your ballot. This will lock the UI down, preventing additional edits, and notify VotingWorks that your ballot is ready for review.

<div><figure><img src="../.gitbook/assets/20-finalize.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/21-finalize.png" alt=""><figcaption></figcaption></figure></div>
