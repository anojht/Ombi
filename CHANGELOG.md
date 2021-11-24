# [4.8.0](https://github.com/anojht/Ombi/compare/v3.0.3030...v4.8.0) (2021-11-24)


### Bug Fixes

* :adhesive_bandage: See if this fixes the proxy issue ([74d1aca](https://github.com/anojht/Ombi/commit/74d1acae499707a7e21401f53eb2bb90c5bb9cfa))
* :bookmark: Set version to correct number ([1a7b9b5](https://github.com/anojht/Ombi/commit/1a7b9b50578675532fdb0f656cbaf51306166b84))
* :bug: bump ver ([5207b21](https://github.com/anojht/Ombi/commit/5207b21f2f98cc63f16a72bd79ecac6abf838139))
* :bug: Fixed Ombi not writing the baseUrl correctly ([e9cc8b6](https://github.com/anojht/Ombi/commit/e9cc8b6fe71d3e10c1a901e70227989b3362afe3))
* :bug: Fixed the issue parsing TheMovieDB dates. They have broken something... ([6e397e0](https://github.com/anojht/Ombi/commit/6e397e02e95f894a92e8bf02428efdcac1275b31))
* :bug: Fixed the issue where the user management login dates were not local time ([97be373](https://github.com/anojht/Ombi/commit/97be3737700ed7b1ee915dbcd9f44103665d472c)), closes [#2925](https://github.com/anojht/Ombi/issues/2925)
* :bug: Fixed the issue where we were not generating the newsletter plex mediaserver link correctly ([b6064e9](https://github.com/anojht/Ombi/commit/b6064e9308ee1218517f54d331c9bd7953ca631e))
* :bug: Fixed the MySQL issue after .net 6 upgrade [#4393](https://github.com/anojht/Ombi/issues/4393) ([fea7ff0](https://github.com/anojht/Ombi/commit/fea7ff05139e9ff50c8097fa5389b4ef9ad21a15))
* :bug: Fixed where the Play On {MediaSever} was not appearing for TV Shows ([06b60ee](https://github.com/anojht/Ombi/commit/06b60ee9d2bab4bef24ba3d9c3a6830a12bc3c0f)), closes [#4303](https://github.com/anojht/Ombi/issues/4303)
* :bug: Hides no results message during search. ([#4375](https://github.com/anojht/Ombi/issues/4375)) ([b819b0e](https://github.com/anojht/Ombi/commit/b819b0e007e578bf3d8425f19591f87029c64d06))
* :bug: Pretending to fix a bug ([5351c14](https://github.com/anojht/Ombi/commit/5351c14cb087f9ecbb37b784724bb35107d17cb8))
* :bug: Really really fix it this time? ([543d36e](https://github.com/anojht/Ombi/commit/543d36e5615341bc8378cac377b843a3dbc1ef99))
* :bug: Set the real tag version now ([9287d83](https://github.com/anojht/Ombi/commit/9287d83c134e62c9f0a5d271cfd88eefc9dcae39))
* :bug: Small change to the URL we generate for the Play on Plex link ([e8810e8](https://github.com/anojht/Ombi/commit/e8810e82b1a8ecc28869186f63708f25c423b3d6))
* :bug: Stop Devops from building and releasing, GH Actions will now call the APT Build ([1fda2a1](https://github.com/anojht/Ombi/commit/1fda2a1d37c1182177fdca55e38b98a85dc1fe05))
* :bug: updated contributors PAT ([a1d22db](https://github.com/anojht/Ombi/commit/a1d22db4d14c63c39e79d47d99cc7ca2efe393df))
* :bug: Upload the correct artifacts ([a249805](https://github.com/anojht/Ombi/commit/a2498051cfd679dd19206571883a08d77e159e2b))
* :fire: Really fix the base url issue this time ([9f36923](https://github.com/anojht/Ombi/commit/9f36923c51bfabf9cb026f2da14f9947050af0d9))
* **#4344:** :bug: Fixed an issue where we errored on Plex Episode Scan ([cd5532f](https://github.com/anojht/Ombi/commit/cd5532fa8f7ebbfaf942841398672bafb9a405d4))
* **#4345:** :bug: Fixed the issue where denied requests we not appearing correctly ([5a2f652](https://github.com/anojht/Ombi/commit/5a2f652a28f5699dd667afef8dde129817e53392))
* **4153:** :bug: fixed gravitar issues ([ec963d8](https://github.com/anojht/Ombi/commit/ec963d869a2bf57edfcfef418e2bf8a1d679d8ca))
* **details:** :alien: Removed the RT API calls from the frontend for now ([99c7289](https://github.com/anojht/Ombi/commit/99c728918e74805a0b2ecdb72db41d45b57b619e)), closes [#4305](https://github.com/anojht/Ombi/issues/4305)
* **discover:** :bug: Display TV + movies on actor page in user language ([#4395](https://github.com/anojht/Ombi/issues/4395)) ([fe635c7](https://github.com/anojht/Ombi/commit/fe635c7106bc487ff879bdc8a73bab16cb389b97))
* **discover:** :bug: Fixed up the discover lists, ([fc69158](https://github.com/anojht/Ombi/commit/fc691585976893f69b5c4806147afbd68bdaeb61))
* **discover:** :bug: Made the poster images on discover the same size no matter how many results there are ([78b9eef](https://github.com/anojht/Ombi/commit/78b9eef48322d44e6c393a8075d486580dfe4027))
* **discover:** TV shows now display on the Actor Pages ([#4388](https://github.com/anojht/Ombi/issues/4388)) ([6b716e7](https://github.com/anojht/Ombi/commit/6b716e722076e3d1e6bf2097c5263645d5ea9edf))
* **emby:** :bug: Fixed an issue where we slightly broke the full sync ([332d934](https://github.com/anojht/Ombi/commit/332d9344d002a5ffd5aeac516c7441dcdec52248))
* **issues:** :bug: Added the issue category to the issue 'cards' [#4403](https://github.com/anojht/Ombi/issues/4403) ([a3739f3](https://github.com/anojht/Ombi/commit/a3739f375c49f48e34da12f0a74e4e068f12ab40))
* **issues:** :bug: Added the issues back to the details page for TV Shows ([0225000](https://github.com/anojht/Ombi/commit/02250000c08a253e57d8a0a855c2d30b8a1e5baa))
* **issues:** :bug: Fixed an issue where you couldn't navigate to the details page from TV issues ([1a2825b](https://github.com/anojht/Ombi/commit/1a2825bf3839b891b16e1dde4030afe53efe090e))
* **issues:** :bug: Fixed where we did not show the poster when an issue is raised for media we do not have a request for [#4402](https://github.com/anojht/Ombi/issues/4402) ([15e37b5](https://github.com/anojht/Ombi/commit/15e37b532a83097dbdf1a9fea3eead7d0e211898))
* **newsletter:** :bug: Fixed a few small bugs in the newsletter ([21dba4c](https://github.com/anojht/Ombi/commit/21dba4c524b98b9f2b883d97e7e13329425a8762))
* **oauth:** :bug: Fixed an issue where on occasions the Plex OAuth wouldn't work ([ce1ed01](https://github.com/anojht/Ombi/commit/ce1ed01a5f1a6e99d37a3cf32e53cf5de4f5943b))
* **permissions:** :bug: Improved the security around the role "Manage Own Requests" ([#4397](https://github.com/anojht/Ombi/issues/4397)) ([334a32b](https://github.com/anojht/Ombi/commit/334a32bca42f90198d9b720d2bdb710a583be47f)), closes [#4391](https://github.com/anojht/Ombi/issues/4391)
* **request-limits:** :bug: Fixed the issue where we were calculating Tv Request limit reset date incorrectly ([ceaec3f](https://github.com/anojht/Ombi/commit/ceaec3feb0c9fbdab48595d7e425930a39d87ad5))
* **request-list:** :bug: Fixed an issue where the bulk delete would not work for movie requests ([4b540fb](https://github.com/anojht/Ombi/commit/4b540fb45bcc389664f0953159802288d005db9f))
* **request-list:** :bug: Fixed an issue where the request options were not appearing for Music requests ([c0406a2](https://github.com/anojht/Ombi/commit/c0406a2ddebafb03d98ed25cdf7d89dc9a600c7d))
* **search:** :bug: Fixed an issue where changing the filter wouldn't refresh the search results ([10f5e05](https://github.com/anojht/Ombi/commit/10f5e056c8257f8b8fe954bfbc70d3c3daa7a8e3))
* **search:** Fixed some cases where search wouldn't work correctly ([#4398](https://github.com/anojht/Ombi/issues/4398)) ([4410790](https://github.com/anojht/Ombi/commit/4410790bc096826bc11554098f846e3acb59589a))
* **settings:** :bug: Fixed the issue where you couldn't save the Plex settings ([89a856a](https://github.com/anojht/Ombi/commit/89a856a5d22a5f517702642876652d451f6e9b3e))
* src/Ombi/ClientApp/package.json & src/Ombi/ClientApp/yarn.lock to reduce vulnerabilities ([294b075](https://github.com/anojht/Ombi/commit/294b075b4e0c0eec5693cc5a9af62e6f7cd65004))
* src/Ombi/ClientApp/package.json & src/Ombi/ClientApp/yarn.lock to reduce vulnerabilities ([2b27b0d](https://github.com/anojht/Ombi/commit/2b27b0d65a21a29a5640551815079d6ccada6753))
* src/Ombi/package.json to reduce vulnerabilities ([2fe175b](https://github.com/anojht/Ombi/commit/2fe175b165447fae1e09108bd82301660927b775))
* **translations:** 🌐 Localization - Ensuring all of the app including backend are localized [#4366](https://github.com/anojht/Ombi/issues/4366) ([5e140ab](https://github.com/anojht/Ombi/commit/5e140ab6183b887a7665f5e870eb0bd05d487ace))
* **translations:** 🌐 New translations %two_letters_code% from Crowdin [skip ci] ([8fbd267](https://github.com/anojht/Ombi/commit/8fbd267b516ddaa80fd16c091bae532b860fbf45))
* **translations:** 🌐 New translations en.json from Crowdin [skip ci] ([52eda6a](https://github.com/anojht/Ombi/commit/52eda6ab917a73842bc02b0d8e0c442e564ca8f0))
* **translations:** 🌐 New translations en.json from Crowdin [skip ci] ([1095d52](https://github.com/anojht/Ombi/commit/1095d524962648a1e427f0bcd8105fa734dd5b60))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([c6acb45](https://github.com/anojht/Ombi/commit/c6acb45f8d3f371c0b4024c4272849d0d0cc867f))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([18c220a](https://github.com/anojht/Ombi/commit/18c220a0cd0d19e45a07d0c319da2b9512778a8a))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([b0f3abb](https://github.com/anojht/Ombi/commit/b0f3abb9ceebdbe5d6c20af98b7355df2999eb58))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([77d017b](https://github.com/anojht/Ombi/commit/77d017b3d8ffd1714a2f6efecc8c900d56d062e4))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([f6e9784](https://github.com/anojht/Ombi/commit/f6e9784367d3678d899ed79bef6caa52005b6661))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([601a877](https://github.com/anojht/Ombi/commit/601a87762a2ad393ee5fa2fe52052ceeeefb1bef))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([a4a80ba](https://github.com/anojht/Ombi/commit/a4a80ba4da49733a65e691003646c0f349bd4c5f))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([2961319](https://github.com/anojht/Ombi/commit/2961319f61e95b2871480152b86ddca3375576a1))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([fc8d108](https://github.com/anojht/Ombi/commit/fc8d108b660d53f499538328bfc271b05ac47d2b))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([1e03651](https://github.com/anojht/Ombi/commit/1e03651c3b0eb77e45f9f6c55d31ee672eacd51e))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([c0dd327](https://github.com/anojht/Ombi/commit/c0dd327426514e305a88750d7c3deb21c194108f))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([2156129](https://github.com/anojht/Ombi/commit/2156129f175335746f204bb123035c070f518e96))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([aef0368](https://github.com/anojht/Ombi/commit/aef0368de3aec306245bd1b16bc0de596a20d451))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([a38090b](https://github.com/anojht/Ombi/commit/a38090b8dde17d1d150af0bca2830ea45d013a0e))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([c5f1d33](https://github.com/anojht/Ombi/commit/c5f1d3355758a5c3648479d44e50397c7f6c1a9d))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([3846d56](https://github.com/anojht/Ombi/commit/3846d56a6e561a1b1dc65c385151d90fdd6217ee))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([dafe9c1](https://github.com/anojht/Ombi/commit/dafe9c1a19d84f00c13f0a51ba90927c24282926))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([edb418a](https://github.com/anojht/Ombi/commit/edb418a6f05887c68a0c24c48decc691996f97e4))
* **translations:** 🌐 New translations from Crowdin [skip ci] ([dadabf9](https://github.com/anojht/Ombi/commit/dadabf93e1582a0c39321fd9bf3de3fb11e3f406))
* try and fix the artifact upload ([fb9ff4c](https://github.com/anojht/Ombi/commit/fb9ff4ccde9121dce6da379198de225686123457))
* **user-management:** :bug: Fixed an issue where the Copy users App Link did not generate the correct app link for that user ([8cafcdc](https://github.com/anojht/Ombi/commit/8cafcdcc3baa85c55d75e43835b2289bbea69b0e))


### Features

* :sparkles: Added the ability to provide your own custom plex url ([6c6b7bb](https://github.com/anojht/Ombi/commit/6c6b7bb498f142002e5b407a30896f4aa91a7c6c))
* :sparkles: Added the ability to specify which branch you are on ([61f3e94](https://github.com/anojht/Ombi/commit/61f3e94308fb3d239140b73d34c12f1496459989))
* :sparkles: Added the ability to specify which branch you are on ([777ed2f](https://github.com/anojht/Ombi/commit/777ed2f3224b91a0acb47c30efa96adaaba46fd2))
* :sparkles: Upgrade Ombi to .NET 6 ([#4390](https://github.com/anojht/Ombi/issues/4390)) ([719eb7d](https://github.com/anojht/Ombi/commit/719eb7dbe37b3a72d264e2f670067518eef70694)), closes [#4392](https://github.com/anojht/Ombi/issues/4392)
* **discover:** :lipstick: Moved the advanced search to the nav bar for better discovery ([f83abaf](https://github.com/anojht/Ombi/commit/f83abafdd9fc416c8ca4d99a52b5fc94e0b781fd))
* **emby:** :sparkles: Added a emby recently added sync! ([a0e1406](https://github.com/anojht/Ombi/commit/a0e14068f4bc457f8a4a565de71707a8f16c803c))
* **mass-email:** :sparkles: Added the ability to configure the Mass Email, we can now send BCC and we are less likely to be rate limited when not using bcc [#4377](https://github.com/anojht/Ombi/issues/4377) ([ca655ae](https://github.com/anojht/Ombi/commit/ca655ae57042dec44106a2f2ef5ba2e6f1019ee4))
* **notifications:** :sparkles: Added Partially Available Notifications ([1ef45dc](https://github.com/anojht/Ombi/commit/1ef45dc44c93d566a0f04c011bfcefe2009a24b5))
* **plex:** :zap: Use the new Plex Pass includeGuids feature for syncing plex movies ([7c5646d](https://github.com/anojht/Ombi/commit/7c5646d416372983ac8996b1a6539e671db18c86))
* **request-limits:** :card_file_box: Added new user field migrations to mysql and sqlite ([f73bccb](https://github.com/anojht/Ombi/commit/f73bccbea759fb4aeadc32f94b1ef6c9aecc5e94))
* **request-limits:** :sparkles: Added in the main logic for the new request limits ([70d5bf5](https://github.com/anojht/Ombi/commit/70d5bf52bff2e321fb1f3d00fd1cd1121a2717b7))
* **request-limits:** :sparkles: Added the new request limit options into the user importer ([01d4f4d](https://github.com/anojht/Ombi/commit/01d4f4d718fe85ac181dae52565fb1b427965b4f))
* **request-limits:** :sparkles: Added the new request limit options to the bulk edit ([03bc23a](https://github.com/anojht/Ombi/commit/03bc23a74e4308aa6b4c6b25636edcdeb65c1f0e))
* **request-limits:** :sparkles: Added the UI portion to set the new limits ([978d4ea](https://github.com/anojht/Ombi/commit/978d4ea33b32d5a8333c75e29d4cd702e434c5f0))
* **request-limits:** :sparkles: Request limits are no longer a rolling date. But reset at the start of the week or month depending on the preference ([364b9f1](https://github.com/anojht/Ombi/commit/364b9f11afcd470cc2b112cf81cd840316ddc80e))
* **request-limits:** :sparkles: Updated the RequestLimit Rules to use the new refactored service ([e31ee8d](https://github.com/anojht/Ombi/commit/e31ee8d89213a8fc179db56cc51d3f02648b51ec))
* **request-limits:** :tada: Started on the request limits, applied to the user model ([f5310b7](https://github.com/anojht/Ombi/commit/f5310b786b43b3c00d392da977c2b3367a5e4e11))


### Performance Improvements

* :zap: Use ngxs store for the whole customization section of the app ([97b493d](https://github.com/anojht/Ombi/commit/97b493d869feee59d360b484a6c59388a2aead1f))


### Reverts

* Revert "Revert request.service.ts to version on upstream/develop" ([a23c103](https://github.com/anojht/Ombi/commit/a23c1030f487145684f0eab1a57101f422a69f6c))
* Revert "Fixed Plex OAuth, should no longer show Insecure warning" ([cbf331c](https://github.com/anojht/Ombi/commit/cbf331cd09409b58d51506c18e0874aaac747c46))



## [3.0.3030](https://github.com/anojht/Ombi/compare/v3.0.3020...v3.0.3030) (2018-03-14)



## [3.0.3000](https://github.com/anojht/Ombi/compare/v3.0.2970...v3.0.3000) (2018-03-09)



## [3.0.2970](https://github.com/anojht/Ombi/compare/v3.0.0...v3.0.2970) (2018-03-04)


### Reverts

* Revert "Sorting out the current state of migrations" ([3256a74](https://github.com/anojht/Ombi/commit/3256a743d968418885c4a8bafa7dc4a472fafdf8))



