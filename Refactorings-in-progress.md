This page describes all the different things in the codebase that are currently done in multiple ways or have not been fully transitioned into the new (better) way of doing things.

* Removing references to securesocial
  * We used to use securesocial until it no longer met our needs, then we integrated its source code and ripped apart all the features we don't need
  * Goal: To have a more minimal authentication system with fewer moving parts. Remove everything referencing securesocial and simplify the code.
* Locking down the database permissions
  * Making all databases accesses through functions
  * Removing admin rights for the frontend user and the wallet user (currently the same user who is also admin)
  * This will eventually mean that database changes have to be done separately from the code deployment and all changes must be backwards compatible
* Organising configs
  * There's no real "new" way for the configs, but they should be reorganized as we move along
* Removing dead code
  * You may find some dead code. Remove it.
* Translations are a mess
  * We don't have a way of translating strings coming from javascript yet
  * We need a convention for naming translation keys
  * If you think you need new strings, try to reuse existing strings if it makes sense
  * We need to eventually tame these translation strings when we add a second language