See the [[commit history|https://github.com/frozenpandaman/splatnet2statink/commits/master]] for more detailed changes, e.g. weapon/gear database updates, stage additions, I/O improvements, bugfixes, updates for authentication and cookie generation, or other miscellaneous adjustments.

---
#### v1.8.6 (November 4, 2024)
* NSO app version to use now gets fetched from f API

#### v1.8.5 (March 12, 2024)
* Updated regular expression parsing of URL parameters

#### v1.8.4 (May 26, 2023)
* Updated imink API calls

#### v1.8.2 (August 25, 2022)
* Updated parameters used in API calls & Nintendo login step

#### v1.8.0 (August 21, 2022)
* Use imink instead of flapg API for cookie generation (increased stability)

#### v1.7.2 (May 27, 2022)
* NSO app version is now scraped from the iOS App Store rather than Google Play due to updated design

#### v1.7.1 (March 22, 2022)
* Updated headers for Nintendo login step

#### v1.7.0 (December 9, 2021)
* Support for auto-updating NSO app headers via Google Play Store page
* Updated Android user agent string

#### v1.6.0 (October 22, 2021)
* Soft-add `packaging` dependency due to `distutils` deprecation in Python 3.10
* Updated headers for Nintendo login step

#### v1.5.4 (March 16, 2020)
* Updated API calls & headers for Nintendo login step

#### v1.5.3 (August 5, 2019)
* Support for Private Splatfest battles & weapon freshness
* Updated headers for Nintendo login step

#### v1.5.0 (April 29, 2019)
* Fixed autologin & updated flapg API integration

#### v1.4.2 (February 15, 2019)
* Bundled installation support (made [pre-compiled executables](https://github.com/frozenpandaman/splatnet2statink/releases) available for download)

#### v1.4.0 (February 3, 2019)
* Working autologin using new [[splatnet2statink & flapg APIs|api docs]]

#### v1.3.4 (December 4, 2018)
* Support for new Bomb Defense Up DX and Main Power Up abilities
* Further Salmon Run improvements

#### v1.3.1 (November 5, 2018)
* Full Salmon Run support
* Support for `-r` flag in Salmon Run

#### v1.3.0 (October 5, 2018)
* Basic Salmon Run support

#### v1.2.2 (September 30, 2018)
* Support for custom app headers (new [[custom keys]])

#### v1.2.0 (September 22, 2018)
* Full Ver. 4.0 Splatfest support
* Better integration with outside scripts

#### v1.1.5 (June 30, 2018)
* Support for new Octo Expansion parameters (species detection)

#### v1.1.0 (April 29, 2018)
* Ver. 3.0 support (X Rank & Power, top 500 recognition)

#### v1.0.0 (April 10, 2018)
* Implementation of [[splatnet2statink API|api docs]]

#### v0.3.0 (April 4, 2018)
* Python 3 support
* Ability to use of `-r` outside of monitoring mode
* Battle UUIDs; gender detection; Splatfest improvements

#### v0.2.10 (December 15, 2017)
* Full Ver. 2.0 gear support
* Finalized scoreboard sorting algorithm

#### v0.2.0 (December 6, 2017)
* [[Custom key|custom keys]] support
* Support for star levels, some Ver. 2.0 gear

#### v0.1.0 (November 14, 2017)
* Self-update feature for Git users
* Gear & ability recognition (now supported by stat.ink API v2)

#### v0.0.54 (October 13, 2017)
* Monitoring mode (`-M` flag)
* Ability to find previously-unuploaded battles (`-r` flag)
* Database auto-update functionality

#### v0.0.32 (August 27, 2017)
* Implemented config file
* Ability to hide scoreboard statistics (`-s` flag)

#### v0.0.28 (August 22, 2017)
* Automatic cookie generation via autologin
* Support for non-English games

#### v0.0.16 (August 6, 2017)
* Scoreboard statistics for all players in matches
* Splatfest & Ranked Battle support

#### v0.0.7 (August 2, 2017)
* Basic statistics & online JSON fetching

#### v0.0.1 (July 31, 2017)
* Simple script that posts hardcoded battle data to stat.ink