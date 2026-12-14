# HES VAYU --- Meter Generator Pro

A browser-based utility for preparing meter data and command Excel
files. The application supports meter-number processing, duplicate
prevention through browser-based history, configurable meter templates,
and command generation.

## Features

-   **Meter input:** Paste meter numbers, one per line. Input is
    normalized to uppercase.
-   **Phase detection:** Identifies 1-phase and 3-phase meters using the
    meter-number format.
-   **Duplicate prevention:** Filters duplicate entries within the
    current input and meters already stored in history.
-   **Master data upload:** Import an existing meter list to populate
    the used-meter history.
-   **Command selection:** Select built-in commands or create and save
    custom commands.
-   **Meter templates:** Configure separate 1-phase and 3-phase template
    fields, including firmware, manufacturer, template ID, and
    authentication/encryption keys.
-   **Excel exports:** Generate `Meters.xlsx`, `Commands.xlsx`, and
    `UsedMeters.xlsx`.
-   **Offline-oriented workflow:** The app processes data in the browser
    and stores its history and saved settings in browser local storage.

## Files

Keep the HTML file and its required JavaScript library file together in
the same folder:

-   `HES_VAYU_Privacy_Cleaned.html` --- application interface and logic.
-   `HES VAYU — Meter Generator Pro(2)_files/xlsx.full.min.js.download`
    --- spreadsheet library referenced by the HTML file.

> If the spreadsheet library file is missing or moved, Excel
> import/export functionality may not work. Preserve the relative folder
> structure.

## How to Run

1.  Extract or copy the application files into a folder.
2.  Confirm that the `xlsx.full.min.js.download` file is present in the
    referenced `_files` folder.
3.  Open `HES_VAYU_Privacy_Cleaned.html` in a modern desktop browser
    such as Chrome or Edge.
4.  No application server or installation is required for the normal
    local workflow.

## Basic Workflow

### 1. Enter meter numbers

-   Paste meter numbers into the **Input Meters** area, one meter per
    line.
-   Review the counters for total entries, new meters, phase
    classification, repeated entries, and previously used meters.

### 2. Import existing meter history (optional)

-   Use **Master Data Upload** to import an existing list.
-   Supported file formats shown by the application: `.xlsx`, `.xls`,
    `.csv`, and `.txt`.
-   Imported meter numbers are added to the browser's used-meter
    history. Existing entries are skipped.

### 3. Select commands

-   Choose the commands required for each meter.
-   Use the command editor to add or maintain custom commands if
    required.
-   Check command values and group codes before generating output.

### 4. Configure meter templates

-   Open the template editor.
-   Configure the 1-phase and/or 3-phase fields as required by the
    authorized project configuration.
-   The cleaned application starts with sensitive key, broker, and
    company-specific configuration fields blank. Enter valid values
    locally only when authorized.

### 5. Generate and download files

Generate the files and download the required outputs:

  -----------------------------------------------------------------------
  Output                              Purpose
  ----------------------------------- -----------------------------------
  `Meters.xlsx`                       Contains new, unique meters
                                      eligible for addition.

  `Commands.xlsx`                     Contains command rows generated for
                                      the entered meter list.

  `UsedMeters.xlsx`                   Exports the meter numbers currently
                                      stored in browser history.
  -----------------------------------------------------------------------

The application keeps newly accepted meters in history to help prevent
them from being processed again.

## Data Storage and Privacy

-   Meter history, saved templates, and custom commands are stored in
    the browser's **local storage**.
-   This means the stored data is associated with the browser profile
    and device where the application is used.
-   Clearing browser site data, changing browser profiles, or using
    another device may make the stored history unavailable.
-   The cleaned version uses new local-storage key names. It does not
    automatically restore the previous version's saved history,
    templates, or custom commands.
-   The application is designed for local browser use, but local storage
    is not encrypted. Anyone with access to the same browser profile may
    be able to access stored data.
-   Do not enter real meter lists, credentials, encryption keys, broker
    passwords, or other confidential information on a shared or
    untrusted device.
-   Do not share generated Excel files unless the recipient is
    authorized to receive the data.

## Security Notes

-   Sensitive configuration values were cleared from the cleaned copy.
    Configure them only with approved values and follow your
    organization's credential-handling process.
-   Any credentials or keys that were present in an earlier copy should
    be treated as exposed and rotated through the appropriate system
    owner.
-   Before distributing this application, review the HTML, its companion
    library files, generated spreadsheets, and browser-stored settings
    for confidential information.
-   This README does not certify the application or its outputs for
    production use. Validate generated files against the applicable
    HES/project requirements before operational use.

## Troubleshooting

**The page opens, but Excel features do not work** - Check that the
companion `xlsx.full.min.js.download` file is present in the expected
`_files` folder. - Do not rename or move the companion file unless you
also update the script reference in the HTML.

**Previously used meters are not detected** - Confirm that you are using
the same browser and browser profile. - Check whether browser data or
local storage was cleared. - Remember that the cleaned version uses
fresh storage keys and does not import the previous version's saved
history automatically.

**Template or custom command settings are missing** - Confirm that you
are using the same browser profile. - Re-enter the required settings;
the cleaned copy intentionally starts sensitive fields blank.

**A meter is classified incorrectly** - Review the meter-number format
and the phase-detection rule used by the application. - Verify the
result against the approved meter master data before using the generated
files.

## Important

Use this tool only with data and configurations you are authorized to
process. Always verify meter numbers, template values, command
parameters, and output files before uploading or executing them in an
operational system.
