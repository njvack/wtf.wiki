Notes from meeting:

* Consent? Do we include some kind of consent module, or require that people handle consent externally? (Could come from Qualtrics, etc) We should talk to the IRB (actually likely both health sciences and social sciences) before deciding this. Notably, the consent module would necessarily involve identifiable information.
* We may want to deliver individualized links, but we will definitely want people to be able to use a per-battery login form with generated usernames
* Some kind of Qualtrics integration (embedding? linking?) will probably be better than building extensive questionnaire abilities into the WTF. Keep in mind we'd want to have some way to pass an identifier along as a URL parameter.
* On organizing instruments: maybe tags? I like the [Cognitive Atlas](http://www.cognitiveatlas.org/) from Poldrack et al.
* People would like to be able to download/modify instruments. Probably have some kind of "personal library" for instruments. People would like to be able to share these tasks with each other.
* People would also like to share task *batteries* — collections of tasks and their parameters. (Maybe find a good way to publish them to osf.io?)
* If there's data flagging and commenting, that flagging should show up in data downloads.

### Other questions — followup with Robin

* Is this just for us? Or the world? (My note: how much do we think about installation dependencies?)
* Does this live on our servers?
* What about scaling? What if a thing we're doing goes viral? How do we measure capacity?
* How is data access restricted? By UNIX group? Internal group representation? Do I want to build an authnz management system again?
* What does MTurk integration look like?
* How are instruments and batteries saved and shared?
* How are people notified about new versions of instruments? What happens if parameters change between versions?

