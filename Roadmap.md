A roadmap of features-to-come, in *no particular order.* See the [Home](https://github.com/oliversandli/NimFormattedFile/wiki) page for the feature(s) currently being implemented. See the [Features Log](https://github.com/oliversandli/NimFormattedFile/wiki/Features-Log) for a list of features already implemented.

*Release Code*s are simply official nicknames for each of the features, so that we don't have to say the full name all the time. :upside_down_face:

## Full Help Message

**Release Code:** `FHM`

Implement a complete `--help` message listing all features and with fun formatting.

## Timestamp

**Release Code:** `TmS`

Add the option to include timestamps in files. Maybe even update timestamps in existing files?

## Expanded Library

**Release Code:** `ExL`

Increase the number of included config files, and add options in the installer for choosing all/none/some of those configs, as well as merging options for existing installations.

## Central Config File

**Release Code:** `CCF`

Add a config file for `nff` itself, with options for the user's name, organization, favorite file type, etc.

## Auto-Open

**Release Code:** `AuO`

Add an option in the central config for automatically opening the newly-created file in an editor specified by the user. Default should be `off`.

## Too Much Power... :bomb:

**Release Code:** `TMP`

Allow the user to specify more than one file for creation.
```bash
# before
nff one.file

# after
nff one.file two.second three.yikes four.infpow
```