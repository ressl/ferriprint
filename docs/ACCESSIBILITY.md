# Accessibility in Ferriprint

The goal is to make printer setup, queue management and status messages
usable with a keyboard and assistive technology. This includes the web
administration interface, command-line output and documentation.

## Current limitations and alternatives

A form with many printer options can be difficult to navigate at high zoom.
Terminal output may wrap at a narrow window width. Browser, screen-reader
and printer combinations have not all been tested. Native print dialogs and
vendor controls are provided by the operating system and driver. Mention
which interface you used so the report reaches the right place.

## Report a barrier

[Open an issue](https://github.com/ressl/ferriprint/issues/new?template=accessibility.yml)
or email [Robert Ressl](mailto:rr@ressl.ch) with the subject
`Ferriprint accessibility`. English and German are welcome.
Describe which task was difficult, where you got stuck and what would help.
Details about your environment or assistive technology are optional.
Please omit personal data and private material. No diagnosis or screenshot
is needed.

## Reviewing a change

Check the order of controls, visible focus, labels, validation messages
and keyboard access at 200% zoom. Read CLI output without visual styling.
Use a fictional printer and a blank test document.
This guidance is not a claim of formal accessibility conformance.
