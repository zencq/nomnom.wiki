# Services

To make some of the features of NomNom possible it is necessary to use third-party
services. A subset of these features require internet access to work properly and
others may contribute to the source code but are not used in the executed program.

All these services are explained here in detail.

# GitHub

GitHub is the home of NomNom. Here you will find this wiki, the source code (in
the future), you can create new issues and discussion, and it is used to host the
compiled program.

For that reason NomNom will access [github.com](https://github.com/) whenever something
mentioned below is needed:

* Showing the [changelog](https://github.com/zencq/NomNom.wiki/blob/master/Changelog.md).
* Showing the [roadmap](https://github.com/zencq/NomNom.wiki/blob/master/Roadmap.md).
* Checking for new versions
    * To achieve this a [file](https://github.com/zencq/NomNom/blob/master/AutoUpdater.xml)
      will be downloaded, which contains all necessary information about the latest
      version.
    * If a new version is available, an archive with the latest program files will
      be downloaded if you decide to update.

No personal data are send, only the mentioned files will be downloaded.

<!-- # Crowdin

This is not directly used in the executed program but to improve and add more languages
NomNom will be available in. All changes made on the Crowdin page (see below) will
be mirrored the the GitHub repo.

To help translate NomNom please visit https://crowdin.com/project/zencqnomnom/

Currently the same languages as in the game are available. If you want to add another
one, let us know!

* Chinese, Simplified
* Chinese, Traditional
* Dutch
* English
* French
* German
* Italian
* Japanese
* Korean
* Polish
* Portuguese
* Portuguese, Brazilian
* Russian
* Spanish -->

# Assistant for No Man's Sky API

This amazing collection of APIs was originally created to be used in the [Assistant for No Man's Sky](https://nmsassistant.com/)
app and is created by the author of said app.

Two of those APIs are used in NomNom:

* Getting the live progress of the community research.
    * No personal data are send, only gets the request data.
* Transferring your inventories to the Assistant for No Man's Sky app.
    * The content of your selected inventories will be uploaded. This includes:
        * items
        * quantities
        * types of the inventories
    * In return a code will be received that can be used in the Assistant for No
      Man's Sky app to download the uploaded inventories.

The APICustomizedon can be found at https://api.nmsassistant.com.

# Customizer

The [Customizer by Mjstral aka Meta-Idea](https://nms.center/) is embedded
in NomNom where suitable. You have to explicitly open it and then you can do all
the things that are possible on the web version.

The type and seed will automatically be set as well as the preview triggered when
opened within NomNom.

<!--

The created API is also used to get some of the seed based stats.

-->

# Unleash

Unleash is an open-source feature flagging service. With this it is possible to
lock and unlock certain features without the need to update the program.

This will send your current date and time in UTC and the "Donation E-Mail" field
from settings in some, but not all cases. Beside that it is only requesting the
information whether a flag is enabled.

This is a self-hosted service.

<!-- # Sentry

Sentry is a error tracking and performance monitoring platform. It will provide
critical data to help fixing errors.



This is a self-hosted service. -->
