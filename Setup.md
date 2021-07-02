Thanks for installing ArchiveBox Exporter! Let's get you set up.

## Prerequisites

First of all, you will need an instance of ArchiveBox server running somewhere. It needs to be accessible via HTTP.

> **⚠️ Note:** At the moment, the changes required for this extension to work are not yet merged into the stable release, so you will need to run the `dev` branch of ArchiveBox by following the steps [outlined here](https://github.com/ArchiveBox/ArchiveBox#install-and-run-a-specific-github-branch).

Second, you need to sign in to your ArchiveBox on the same browser the extension is installed on (it will share credentials). Or, if your add page is public (i.e., you have `PUBLIC_ADD_VIEW` set to true), then you can just stay signed out.

## Setup

Setup is super simple! All you need to do is set your ArchiveBox's base URL in the "Config" section of the extension. Enter it with the full protocol and hostname. For example, if your ArchiveBox is located at `https://example.com`, that is what you would set in this field.

Configure the extension with the domains and regexes you'd like to archive (or, if you're in blocklist mode, domains/regexes you'd like to ignore), and you're done. URLs will automatically be sent to your ArchiveBox for archival every 15 minutes. You can see more info regarding configuration [[here|Domain Lists]].

To test that everything works, right click on a page and choose "Archive Current Page" from the context menu, then check your ArchiveBox to see if it's there.

## Help

If you are having issues setting up the extension, feel free to ask for help in the [discussions](https://github.com/tjhorner/archivebox-exporter/discussions) section.