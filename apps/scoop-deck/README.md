# ScoopDeck

ScoopDeck is a native Windows desktop app for managing packages in a local Scoop environment. It brings the installed package list, bucket catalogs, package details, download queue, and Scoop settings into one focused window built with Native Shell and nsh-omarchy components.

![Installed packages in ScoopDeck, with update badges, per-row actions, and an Update all button](preview0.png)

## Installed packages and updates

The Installed tab lists packages found in the local Scoop environment, showing the installed and available versions, source bucket, and description. Packages with an available update carry an Update badge; selecting the update action opens a confirmation with the download size and version change before anything runs.

The list can be filtered by name or description. Update all queues every package with an available update, while individual rows offer update and uninstall actions. The last installed snapshot appears immediately at startup and refreshes in the background.

![The package details side sheet over the Search tab, showing version, bucket, install state, and manifest details for jq](preview1.png)

## Search and package details

The Search tab looks through every added bucket by name and description, ranking name matches first. Selecting a package opens a side sheet with its installed and latest versions, bucket, install state, size, homepage, license, suggested packages, download URL, and manifest path. Package names can be copied from the sheet, and a package can be installed directly from a manifest URL.

Search works across the whole catalog rather than only installed packages, so packages can be inspected before installing them. The layout switches from tables to cards when the window is narrow.

## Downloads, installs, and queue control

ScoopDeck prefetches packages into the Scoop cache and shows staged progress while Scoop verifies, extracts, and links them. Up to three downloads run in parallel while installs and uninstalls run one at a time, keeping the queue readable and the Scoop environment consistent.

Jobs that are preparing, downloading, or waiting can be cancelled from the queue. Once verification, extraction, or finalization has started, the job runs to completion so the package is not left half-installed. Failed jobs can be retried or dismissed, and an error banner keeps the raw Scoop output available for troubleshooting.

## Buckets, settings, and maintenance

The Buckets tab adds known or custom buckets, edits bucket source addresses, and removes buckets without uninstalling their packages. The Settings tab collects appearance controls, language and theme preferences, download options, proxy configuration, common Scoop settings, Scoopfile backup and restore, and cache cleanup.

The interface supports English and Simplified Chinese, follows the Windows language by default, and switches live. Theme selection includes following the system appearance or choosing light or dark. Settings are stored locally, and the app writes Scoop configuration atomically while preserving unknown keys.

![Settings in ScoopDeck, with appearance, download, install, and update sections](preview2.png)

## Desktop behavior

ScoopDeck runs as a single instance, restores the last window placement, and stays available from the notification area when the window is closed after the first-run tray hint. Keyboard shortcuts cover tab switching, focusing the active tab's search field, refreshing lists, and clearing queries. Background task results can also be delivered as desktop notifications when the main window is hidden.

## Native Shell

The interface is written in TSX with Native Shell (nsh) and nsh-omarchy. Rust native modules read and write Scoop manifests, cache, and configuration, while Scoop performs the actual installs, updates, and uninstalls. The app targets Windows 10 1809 or later and Windows 11, and is open source under the MIT License.

[ScoopDeck on GitHub](https://github.com/JQiue/scoop-deck)
