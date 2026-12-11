# CHANGELOG

## Version 4.0.0

- Breaking: drop the `cmb2/cmb2` Composer requirement; sites must require CMB2 themselves
- Chore: declare CMB2 and OpenPDC Base in the `Requires Plugins` plugin header

## Version 3.2.3

- Refactor: clean up package dependencies

## Version 3.2.2

- Change: open and closed messages today and tomorrow

## Version 3.2.1

- Fix: handle exception thrown by spatie openinghours package when times overlap

## Version 3.2.0

- Change: time delimiter from ':' to '.'
- Change: allow ^5.0 of johnbillion/extended-cpts package besides ^4.0

## Version 3.1

- Chore: allow upgrading cmb2

## Version 3.0

- Refactor: clean-up and implement spatie openinghours package
- Refactor: translatables to Dutch
- Refactor: translatables to Dutch + validate time before returning to the API response
- Chore: update .pot file and remove the others since Dutch is the main language now

## Version 2.2.1

- Fix: var reference and improve textual spelling.

## Version 2.2.0

- Fix: wrong open messages, don't show 'is closed' per default but look for upcoming time slots.

## Version 2.1.2

- Fix: switch to central media site when network media library plugin is active, when necessary.

## Version 2.1.1

- Feat: switch to central media site when network media library plugin is active, when necessary.

## Version 2.1.0

- Feat: support PHP 8 + update deps.

## Version 2.0.14

- Fix: upcoming special days messages overwrites tomorrow messages in API output.

## Version 2.0.13

- Change: remove isOpen check from special message check.

## Version 2.0.12

- Change: delimiter in Time slot class.
- Change: remove past time slots of current day.
- Feat: add weekend validation in CustomOpeningHours.
- Feat: translations.

## Version 2.0.11

- Fix: apecial opening hours not showing in week list.

## Version 2.0.10

- Chore: update dependencies + reference pdc-base plugin from BitBucket to GitHub.

## Version 2.0.9

- Fix: opening hours metabox type from text to time.

## Version 2.0.8

- Change: pdc-special-opening-date optional instead of required.

## Version 2.0.7

### Features

- Feat: special location opening times to default opening hours.

## Version 2.0.6

- Feat: special location opening times.

## Version 2.0.5

- Feat: ID to locations endpoint.

## Version 2.0.4

- Fix: opening hours monday when tomorrow is weekend.

## Version 2.0.3

- Feat: boolean 'openNow' to opening hours in endpoint.

## Version 2.0.2

- Fix: Permission callback in registration rest routes.

## Version 2.0.1

- Fix: incorrect use statement in Location model.

## Version 2.0.0

- Change: architecture in the pdc-base plugin, used as dependency, affects namespaces used.

## Version 1.0.7

- Chore: add custom opening hours with time slots.

## Version 1.0.6

- Fix: check if required file for `is_plugin_active` is already loaded, otherwise load it. Props @Jasper Heidebrink.

## Version 1.0.5

- Change: closed message.

## Version 1.0.4

- Change: add all image sizes with meta data to API output.

## Version 1.0.3

- Change: change opening hour messages.

## Version 1.0.2

- Change: logic for messages in API.

## Version 1.0.1

- Feat: image to API.

## Version 1.0.0

- Init: version.
