# Glance Calendar privacy policy

Effective December 25, 2026 · [Glance Calendar](./)

Glance Calendar is a private, single-account integration. This public information site does not receive Google Calendar data or handle sign-in.

## Access and use

The private dashboard checks the verified Google email address against the authorized account. It reads calendar names, identifiers and event details to display the requested agenda. It writes task titles, due dates, completion status and task identifiers to a separate calendar it creates in Google Calendar. It does not edit events on the owner's other calendars.

## Storage and sharing

The private server stores an OAuth refresh token and the task calendar identifier in access-restricted storage. It processes agenda results in memory and sends them to the owner's authenticated browser. Task records remain in the private task service. Synced events remain in Google Calendar and are subject to its sharing settings. Google data is not sold, used for advertising or shared with unrelated parties.

## Revocation and deletion

Remove Glance Calendar under [Google Account connections](https://myaccount.google.com/connections) to stop future access. The server removes the stored token when Google rejects it as invalid. The owner can remove the stored credentials and calendar identifier directly on the private server, delete synced events or the Glance Tasks calendar in Google Calendar, and delete source tasks in the task service. Revoking access alone does not delete those records.

For privacy questions, use the developer contact on the Google consent screen. Do not post calendar details or credentials publicly.
