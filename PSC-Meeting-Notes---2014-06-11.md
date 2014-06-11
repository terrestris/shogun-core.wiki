TOC

1. Acceptance PSC Voting Process
2. Regular virtual meetings
3. Next Steps
  * SHOGun
  * SHOGun2

Participants
  * CM
  * MJ


# Ad 1: Acceptance PSC Voting Process

  * Till accepted the voting process last Friday (2014-06-06, see https://github.com/terrestris/shogun/wiki/Project-Steering-Committee-(PSC)/1cb4b181317257a3f8ef3148131b2619b2aee081)

  * The new PSC can now make decisions as described here: https://github.com/terrestris/shogun/wiki/Project-Steering-Committee-(PSC)


# Ad 2: Regular virtual meetings

  * we propose to make a biweekly virtual meeting (e.g. skype, google hangout whatever)
    * Voting:
      * MJ: +1
      * CM: +1
      * TA: 
  * the meetings should be documented in this wiki 
  * We shall make it easy to participate at the call by announicing it on the mailingklist 24h before actually holding the meeting
  * If some topics are not fit for the genral public we reserve the right to speak about these only with PSC-members
   

# Ad 3.1: Next steps SHOGun
  * Current PRs
    * https://github.com/terrestris/shogun/pull/49 (layzy-Loading Users-Modules)
      * Review will follow at the start of the next week.
      * Very important as main functionality isn't fully provided without this being merged (or something appropriate)
      * The PSC agrees that the review process of such a 'trivial'/'small' cvhange is too hard and should nbe made easier
      * The reason is the currently 'unstructured' usage of various fetch-types
      * We need some sort of guideline here.
  * getAppContext
    * CM raises issue with securuity annotation and missing real functionality (empty HashMap being returnd plus logged in user)
      * CM will create one or more PRs too change that method as outlibned below
        * Secured for anon
        * Hashmap will have the keys `maplayers`, 'mapcponfig' & `modules`
```java
  appDataMap.put("mapConfig", user.getMapConfig());
  appDataMap.put("mapLayers", appMapLayers);
  appDataMap.put("modules", appModules);
```
        * MJ agrees with the general structure of the above and is willing to provide a review


# Ad 3.2: Next steps SHOGun2
  * 
      