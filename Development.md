# Development

* [[Development:-Administration-and-Team]]
* [[Development:-Maildir-SyncBack]]
* [[Development:-UTF-8]]
* [[Development:-Releasing-a-new-sup]]
* [[Development:-Crypto]]

## Useful pages

* [[Running from git]]
* [[Running More Than One Sup At A Time]]
* [[Using RVM for different ruby environments]]
* [[Programmatically Accessing Sups Index]]
* [[Contributing]]

## Mailing list
* [sup-devel mailinglist](http://rubyforge.org/pipermail/sup-devel/) Development specific talk
* Also check out the sup-talk list

## Roadmap

## Sup-0.13 line
* Efforts to support Ruby 1.8 will continue on the 'line-0.13' branch. Development for Ruby 1.9 has already started to diverge.

## Sup-0.14
* Continued bug fixes and stepwise feature implementations which do not break existing setups, supporting Ruby 1.9.
* Migrate to Psych (issue #17) [X]
* Get rid of Iconv (issue #23) [/]
* Include maildir-syncback?

## Sup-future
* Support Ruby 2.0.0 (milestone 2) and 1.9
* Remove all deprecated and abandoned dependencies and components:
  * Switch to Mail from RMail
* Implement IMAP syncback support ([[Development:-Maildir-SyncBack]])
* Update to version 2 of the gpgme gem
* Get UTF-8 encoding right ([[Development:-UTF-8]])

## Roles and tasks
This list shows who is the main person responsible for each task. The responsibility may be shared and we hope several people will contribute to each:

- Getting a release of sup-0.13 (for ruby 1.8 and ruby 1.9): maintainers
- Managing the 'maildir-sync' branch: @ericweikl + maintainers
- Home page: @jof + maintainers
- Setting up a consistent infrastructure: maintainers
- Managing the 'sup-two' branch: maintainers
