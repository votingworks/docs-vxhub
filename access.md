# Access

VotingWorks grants access to authorized users, who can then log in using allowed authentication methods. We support two-factor authentication as well as integrations with state identity providers.

The VxHub data model includes:

* Jurisdictions — These typically correspond to a county or in some cases a municipality.
* Organizations — These typically correspond to a state and contain many jurisdictions.

Elections are tied to jurisdictions.

Users can be one of the following:

* Jurisdiction users with access to a single jurisdiction or a list of jurisdictions.
* Organization users with access to all jurisdictions in an organization.

Below is a sample login page. The exact login page that a user will see will depend on their jurisdiction/state's allowed authentication methods.

<div align="center"><figure><img src=".gitbook/assets/02-login-page.png" alt="A sample login page with email address and password fields and a Continue button" width="563"><figcaption></figcaption></figure></div>
