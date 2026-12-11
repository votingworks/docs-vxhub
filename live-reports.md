# Live Reports

Our voting machines are fully offline, but we still provide a means of securely transmitting status and results data to a central office via our Live Reports feature.

Before Live Reports can receive anything, the election must be exported and VxScan configured with its election package. Until the election is exported, the Live Reports screen says the election has not yet been exported.

Our precinct tabulators can be configured to surface a QR code on polls open and polls close. This QR code contains digitally signed status data and, in the case of polls close, digitally signed pre-adjudication results data. When scanned by a standard smartphone, the QR code will auto-submit the status and results to your VxHub. VxHub will verify the digital signature on the data to ensure its authenticity before accepting it. You'll see a screen like the ones below after scanning the QR code.

<div><figure><img src=".gitbook/assets/vxhub-report-polls-opened.png" alt="The Polls Opened Report Sent page on a phone" width="188"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxhub-report-polls-closed.png" alt="The Polls Closed Report Sent page on a phone, with the tally below" width="188"><figcaption></figcaption></figure></div>

Your VxHub will then update the polling place's status in realtime on the Live Reports screen and add the report to its activity log.

<figure><img src=".gitbook/assets/vxhub-live-reports-polls-open.png" alt="The Live Reports screen after polls opened reports have arrived" width="563"><figcaption></figcaption></figure>

When you scan a polls close QR code, not only will the polling place's status update, but you'll additionally be able to view pre-adjudication results in VxHub.

<div><figure><img src=".gitbook/assets/vxhub-live-reports-polls-closed.png" alt="The Live Reports screen after polls closed reports have arrived" width="375"><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/vxhub-live-reports-tally-report.png" alt="The unofficial tally report with vote totals for each contest" width="375"><figcaption></figcaption></figure></div>
