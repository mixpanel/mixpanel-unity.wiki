#### [v1.1.1](https://github.com/mixpanel/mixpanel-unity/releases/tag/v1.1.1)
_December 18th - 2017_
* Bug fixes

#### [v1.1.0](https://github.com/mixpanel/mixpanel-unity/releases/tag/v1.1.0)
_October 6th - 2017_
* Improvements
  * Persist `alias` and protect users from identifying the user as their `alias`
  * Reset `distinct_id` and `alias` when `reset` is called
  * Clean ups
* Fixes
  * Switching platforms could lead to `MixpanelPostProcessor` been executed at the wrong time
  * Reversed the attribution of app build number and version string (`$app_build_number` and `$app_version_string`)
  * Fix crash occurring only for Android when `AdvertisingIdClient.Info.getId()` was returning null. 

#### [v1.0.1](https://github.com/mixpanel/mixpanel-unity/releases/tag/1.0.1)
_June 16th - 2016_

* iOS
  * Added optional support for `advertisingIdentifier`
  * Added support for Bitcode
* Windows
  * Added missing dependency for x86 and x86_64
* All Platforms
  * Networking now respects the HTTP `Retry-After` header
  * Networking now backs off exponentially on failure

#### [v1.0.0](https://github.com/mixpanel/mixpanel-unity/releases/tag/1.0.0)
_June 3rd - 2016_

We are thrilled to release the official Mixpanel Unity SDK. Some links to get started:

* [Official documentation](https://mixpanel.com/help/reference/unity)
* [Full API Reference](http://mixpanel.github.io/mixpanel-unity/api-reference/annotated.html)
* [Sample application](https://github.com/mixpanel/mixpanel-unity/tree/master/deployments/UnityMixpanel/Assets/Mixpanel/Sample)