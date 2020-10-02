A roadmap of features-to-come, in *no particular order.* See the [Home](https://github.com/oliversandli/NimFormattedFile/wiki) page for the feature(s) currently being implemented. See the [Features Log](https://github.com/oliversandli/NimFormattedFile/wiki/Features-Log) for a list of features already implemented.

*Codename*s are simply official nicknames for each of the features, so that we don't have to say the full name all the time. :upside_down_face:

## Project Creation

**Codename:** `PrC`

Implement a second "mode" for `nff` that initializes a project according to the rules specified in a config file. For instance:
```bash
nff --project=pr1 my_cool_project
cd my_cool_project
```
Or just
```bash
nff my_cool_project
```
Since directories don’t have file extensions, nff could just assume that since no extension was given, it should create a project.

Ideas:
* Git initialization.
* GitHub integration.
* List of default files to create.
* Name files according to the name of the project.

## Timestamp

**Codename:** `TmS`

Add the option to include timestamps in files. Maybe even update timestamps in existing files?

## Expanded Library

**Codename:** `ExL`

Increase the number of included config files, and add options in the installer for choosing all/none/some of those configs, as well as merging options for existing installations.

## Central Config File

**Codename:** `CCF`

Add a config file for `nff` itself, with options for the user's name, organization, favorite file type, etc.

## Auto-Open

**Codename:** `AuO`

Add an option in the central config for automatically opening the newly-created file in an editor specified by the user. Default should be `off`.

## Too Much Power... :bomb:

**Codename:** `TMP`

Allow the user to specify more than one file for creation.
```bash
# before
nff one.file

# after
nff one.file two.second three.yikes four.infpow
```