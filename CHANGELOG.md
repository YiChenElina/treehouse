# Changelog

## [4.0.0](https://github.com/YiChenElina/treehouse/compare/v3.1.8...v4.0.0) (2026-12-23)


### ⚠ BREAKING CHANGES

* **cmd:** `treehouse return` now exits 3, not 0, when it leaves a dirty worktree in place, and `treehouse get` does the same when its subshell exits leaving one dirty. Callers that read exit 0 as "the slot was released" were reading the bug this fixes; scripts under `set -e`, or using `treehouse return "$p" && next-step`, will now stop or branch differently at a dirty abort. Pass --force to clean and return, or treat exit 3 as "not returned".
* **cmd:** the `treehouse destroy --force` flag is removed. Replace it with the specific --include-unlanded / --include-in-use / --include-leased flag(s) for the risk you intend to override, plus --yes, and pass an explicit pool path to --all.

### Features

* add --root flag and TREEHOUSE_ROOT env for the worktree root ([#93](https://github.com/YiChenElina/treehouse/issues/93)) ([30ab9c8](https://github.com/YiChenElina/treehouse/commit/30ab9c83107fe0f669c964df4d40e92974237c5c))
* add Nix package manager install support ([#113](https://github.com/YiChenElina/treehouse/issues/113)) ([9e19b7e](https://github.com/YiChenElina/treehouse/commit/9e19b7e4acd1473bf3d28c2914c063f9fdb168d8))
* add no-fetch worktree acquisition ([0430812](https://github.com/YiChenElina/treehouse/commit/0430812fcb52318d17469fd85dddc3248dcab8e6))
* add opt-in branch creation to treehouse get ([#150](https://github.com/YiChenElina/treehouse/issues/150)) ([fb989ba](https://github.com/YiChenElina/treehouse/commit/fb989bac0c669ed7e7aa554f6e6601a27fc3524f))
* add per-acquisition file seeding manifests ([#131](https://github.com/YiChenElina/treehouse/issues/131)) ([c29d781](https://github.com/YiChenElina/treehouse/commit/c29d78169e0254ce9ca21135f4ec07af4f84e175))
* **cmd:** add global prune mode ([#26](https://github.com/YiChenElina/treehouse/issues/26)) ([7db3b66](https://github.com/YiChenElina/treehouse/commit/7db3b6667a91e908e66ccc43612adc2110e9e94b))
* **cmd:** make destroy safe by default ([#37](https://github.com/YiChenElina/treehouse/issues/37)) ([f41d861](https://github.com/YiChenElina/treehouse/commit/f41d861cec9f9dc4c9339db8f7d7004388b753b4))
* **cmd:** report checked-out branches in status ([#134](https://github.com/YiChenElina/treehouse/issues/134)) ([3f85d61](https://github.com/YiChenElina/treehouse/commit/3f85d61e26444a176f216121ee1048439bf589d8))
* **cmd:** return a worktree by name and add return --all ([#143](https://github.com/YiChenElina/treehouse/issues/143)) ([1aaf679](https://github.com/YiChenElina/treehouse/commit/1aaf6795c578d036cfe2e322ac5b0ab6d8ac9bd4))
* **config:** add configurable root for pool directory ([#12](https://github.com/YiChenElina/treehouse/issues/12)) ([f36cf2b](https://github.com/YiChenElina/treehouse/commit/f36cf2b2fb0f0ed5264de567b840b88d2dd7bd9a))
* **fileclone:** add opt-in APFS sharing for fresh Git worktrees ([#153](https://github.com/YiChenElina/treehouse/issues/153)) ([117a24a](https://github.com/YiChenElina/treehouse/commit/117a24aff569e0ab531e219c6d78ff6cb76bc934))
* initial project setup ([c8fd4e2](https://github.com/YiChenElina/treehouse/commit/c8fd4e26c329eb5736c1e1d3a273ad5216da5185))
* **nix:** add flake.nix and flake.lock ([#15](https://github.com/YiChenElina/treehouse/issues/15)) ([f5928d6](https://github.com/YiChenElina/treehouse/commit/f5928d6b87d1bb07522f3e87a68ab36d6604b7bf))
* **pool:** add durable worktree leases ([#35](https://github.com/YiChenElina/treehouse/issues/35)) ([8126ad3](https://github.com/YiChenElina/treehouse/commit/8126ad367bd335c0743ec9125d696b1724c4a392))
* **pool:** add lease command to durably lease an existing worktree ([#128](https://github.com/YiChenElina/treehouse/issues/128)) ([d958949](https://github.com/YiChenElina/treehouse/commit/d95894946dbaa6040fb459f78fbe0fdd5070b9c3))
* **pool:** add return --if-clean ([#217](https://github.com/YiChenElina/treehouse/issues/217)) ([a90d8c5](https://github.com/YiChenElina/treehouse/commit/a90d8c5f073b4298e5a94c33e1ba942857d82d29))
* **pool:** add stable lease identities ([#68](https://github.com/YiChenElina/treehouse/issues/68)) ([63a630b](https://github.com/YiChenElina/treehouse/commit/63a630b3ec162291ea4c98584f1ae2b00e2066cb))
* **pool:** add user lifecycle hooks ([#22](https://github.com/YiChenElina/treehouse/issues/22)) ([39a2b76](https://github.com/YiChenElina/treehouse/commit/39a2b7605464f0a2796ff22a37d5a9a0fb0266e9))
* **pool:** automatically free safe recovered slots ([#159](https://github.com/YiChenElina/treehouse/issues/159)) ([0656fe4](https://github.com/YiChenElina/treehouse/commit/0656fe4980905b01daa5176a53c57f7f345d559a))
* **pool:** classify orphaned worktrees during prune ([#28](https://github.com/YiChenElina/treehouse/issues/28)) ([ff7cf8b](https://github.com/YiChenElina/treehouse/commit/ff7cf8ba77913f24e78fbecc0c399c73ff2abaf6))
* **pool:** make where a new pool worktree is placed configurable ([#140](https://github.com/YiChenElina/treehouse/issues/140)) ([48c3134](https://github.com/YiChenElina/treehouse/commit/48c31341f5e3fc373348187d342b23264a3a339f))
* **pool:** opt-in unique worktree directory names for get ([#126](https://github.com/YiChenElina/treehouse/issues/126)) ([d2b2d58](https://github.com/YiChenElina/treehouse/commit/d2b2d5888b0851e6ad8ec06585f1fd2a87c2420f))
* **pool:** seed ignored files from .worktreeinclude ([#129](https://github.com/YiChenElina/treehouse/issues/129)) ([221c17a](https://github.com/YiChenElina/treehouse/commit/221c17ad721d9eb0ca7b7aa30ad90e7231693235))
* **pool:** support configurable base branch for get ([#119](https://github.com/YiChenElina/treehouse/issues/119)) ([ae39cf8](https://github.com/YiChenElina/treehouse/commit/ae39cf88e7f39f6f886ba6938944ad0d68caf32f))
* **prune:** add safe stale worktree pruning ([#24](https://github.com/YiChenElina/treehouse/issues/24)) ([ff88a8c](https://github.com/YiChenElina/treehouse/commit/ff88a8c9f5872b23bcf57fd3530df8fe6264db2c))
* **status:** show current worktree status ([df2c20b](https://github.com/YiChenElina/treehouse/commit/df2c20b0d9052104462b229668f9216178ecb66c))
* use latest default branch for worktree ([59a4b00](https://github.com/YiChenElina/treehouse/commit/59a4b00e68dd0f935bbb388589511e32324092d9))
* **vcs:** add opt-in Jujutsu (jj) workspace backend behind a VCS seam ([#100](https://github.com/YiChenElina/treehouse/issues/100)) ([8cc0af6](https://github.com/YiChenElina/treehouse/commit/8cc0af6335d6f0da5011812b67596e52e3e11c59))
* **vcs:** slot-flavor dispatch, flavor-aware acquire, and markerless fail-closed hardening ([#110](https://github.com/YiChenElina/treehouse/issues/110)) ([397e05f](https://github.com/YiChenElina/treehouse/commit/397e05f3561609f5d1e90c26c1f9471b8f5d4dff))


### Bug Fixes

* add /v3 major version suffix to module path ([#167](https://github.com/YiChenElina/treehouse/issues/167)) ([0c7de1e](https://github.com/YiChenElina/treehouse/commit/0c7de1e65b730a3fe534cd76cb8ff06a9495075e))
* app update permission error ([498d59b](https://github.com/YiChenElina/treehouse/commit/498d59b8ad9762b87b6aab69da12184f0e447bc4))
* CI failures ([9b4f3d1](https://github.com/YiChenElina/treehouse/commit/9b4f3d13bc6a024be5534ab9a1a405aaf18029d2))
* **ci:** make update-vendor-hash fork-aware for checkout and push ([#105](https://github.com/YiChenElina/treehouse/issues/105)) ([ccbde47](https://github.com/YiChenElina/treehouse/commit/ccbde47f10a5569e17ce476df14ea1c50656e27c))
* **ci:** suppress pull_request runs on release-please PRs ([#77](https://github.com/YiChenElina/treehouse/issues/77)) ([23248e7](https://github.com/YiChenElina/treehouse/commit/23248e7bed8845b0bd9191c425ca92deaf962b6b))
* **cli:** expose version flag and set rootCmd.Version ([5d7830c](https://github.com/YiChenElina/treehouse/commit/5d7830c55d162f574b3dcc91e619eeb262ea2954))
* **cmd:** detach worktrees before pool reuse ([#19](https://github.com/YiChenElina/treehouse/issues/19)) ([8375981](https://github.com/YiChenElina/treehouse/commit/837598146686d2313ce3d8088c39e604a762bcd0))
* **cmd:** exit non-zero when a dirty worktree is not returned ([#138](https://github.com/YiChenElina/treehouse/issues/138)) ([beadc45](https://github.com/YiChenElina/treehouse/commit/beadc458a710771cbc8a57a7abf83c11cb6f5b1c))
* **cmd:** paste-safe dirty non-TTY return --force hints ([#122](https://github.com/YiChenElina/treehouse/issues/122)) ([b16d226](https://github.com/YiChenElina/treehouse/commit/b16d22621f3e7c943f07f51fb1ab236d12cf0f34))
* **cmd:** resolve main repo root for pool commands run inside a worktree ([#51](https://github.com/YiChenElina/treehouse/issues/51)) ([807a249](https://github.com/YiChenElina/treehouse/commit/807a2495416a8ecc72a5689cbbae9114be924f11))
* **config:** warn when repository hooks are ignored ([#141](https://github.com/YiChenElina/treehouse/issues/141)) ([c5d33a2](https://github.com/YiChenElina/treehouse/commit/c5d33a282b98ed7a2656050f6ea52855975ae2e4))
* detect squash-merged worktrees ([#88](https://github.com/YiChenElina/treehouse/issues/88)) ([2743068](https://github.com/YiChenElina/treehouse/commit/274306856cad7619cd677a54fd70d83609c024c7))
* **get:** skip reclaiming a pool slot that holds unlanded work ([#104](https://github.com/YiChenElina/treehouse/issues/104)) ([53a7d7b](https://github.com/YiChenElina/treehouse/commit/53a7d7bcf8cbc390317e23a846070196bb7232f1))
* ignore in-project pool via .git/info/exclude ([f24fc4d](https://github.com/YiChenElina/treehouse/commit/f24fc4de5fff369c46388df2a39d43dfa943791d))
* install under ~/.local/bin when in PATH ([5e3584f](https://github.com/YiChenElina/treehouse/commit/5e3584f30010899819a92cadcb990507ead4dfcd))
* **installer:** resolve latest release without GitHub API ([#197](https://github.com/YiChenElina/treehouse/issues/197)) ([451cde5](https://github.com/YiChenElina/treehouse/commit/451cde531ee52bca3ecefca20ff20d0f311d2a2a))
* **nix:** drop x86_64-darwin and update flake.lock ([#182](https://github.com/YiChenElina/treehouse/issues/182)) ([0ce4e68](https://github.com/YiChenElina/treehouse/commit/0ce4e682d17f3ef896804c77536e3afee1500e04))
* pin nix-build to flake-locked nixpkgs and extract package.nix ([#135](https://github.com/YiChenElina/treehouse/issues/135)) ([81176c8](https://github.com/YiChenElina/treehouse/commit/81176c8bd7df56fca4cdfdfd809d627d766f05ad))
* **pool:** adopt pre-3.0 state instead of quarantining it as recovered ([#156](https://github.com/YiChenElina/treehouse/issues/156)) ([641ff3b](https://github.com/YiChenElina/treehouse/commit/641ff3bf8798e04e4ec86fa9c1568e83942b8814))
* **pool:** guard against invalid worktree registrations ([#200](https://github.com/YiChenElina/treehouse/issues/200)) ([49d95b4](https://github.com/YiChenElina/treehouse/commit/49d95b40545a968a85d1f0fda210ccf4a0fab31f))
* **pool:** let prune and destroy reclaim worktrees from other clones in a shared pool ([#146](https://github.com/YiChenElina/treehouse/issues/146)) ([0a6ad85](https://github.com/YiChenElina/treehouse/commit/0a6ad8542b44b71f9c16d030626da74651c353b1))
* **pool:** make state persistence atomic and recoverable ([#55](https://github.com/YiChenElina/treehouse/issues/55)) ([2d618be](https://github.com/YiChenElina/treehouse/commit/2d618bee7b7c5e67e2572f1c6c6e3c909e7d5082))
* **pool:** merge state entries that record one worktree under two paths ([#215](https://github.com/YiChenElina/treehouse/issues/215)) ([8f6db39](https://github.com/YiChenElina/treehouse/commit/8f6db39f7a2fd0bbaae4ce8de07a17abce46fecc))
* **pool:** preserve worktree identity across symlinked pool paths ([#208](https://github.com/YiChenElina/treehouse/issues/208)) ([d867d30](https://github.com/YiChenElina/treehouse/commit/d867d304bd617b804772abb8298ba08af0fbfd8b))
* **pool:** prune stale worktree registrations before adding in get ([4d6516a](https://github.com/YiChenElina/treehouse/commit/4d6516a5e93730e951ccbc972313978a50601895)), closes [#31](https://github.com/YiChenElina/treehouse/issues/31)
* **pool:** reclaim empty leftover slot directories on get ([#186](https://github.com/YiChenElina/treehouse/issues/186)) ([cd82674](https://github.com/YiChenElina/treehouse/commit/cd8267473d0d19655eb2b8bd8a5820501043dd9b))
* **pool:** report only the processes return would terminate in status ([#139](https://github.com/YiChenElina/treehouse/issues/139)) ([a04c1ae](https://github.com/YiChenElina/treehouse/commit/a04c1ae35b5a656f3f6cf2142dae559e0103bdb2))
* **pool:** reuse a pooled worktree only for the clone that owns it ([#145](https://github.com/YiChenElina/treehouse/issues/145)) ([c1adb35](https://github.com/YiChenElina/treehouse/commit/c1adb3504f4f8dd49cb4e22b11656cb519245fb7))
* **pool:** stop get from deregistering live slots it cannot see ([#198](https://github.com/YiChenElina/treehouse/issues/198)) ([0e442c0](https://github.com/YiChenElina/treehouse/commit/0e442c0cd9ad5547422552fa0633d278f64e76af)), closes [#194](https://github.com/YiChenElina/treehouse/issues/194)
* **process:** safely clean up lingering worktree processes ([#17](https://github.com/YiChenElina/treehouse/issues/17)) ([d578860](https://github.com/YiChenElina/treehouse/commit/d578860dc40ef2e888fcc17f1d1ee1560a7788f1))
* **process:** wait for SIGKILLed processes to be reaped before return runs git ([#102](https://github.com/YiChenElina/treehouse/issues/102)) ([82dadd4](https://github.com/YiChenElina/treehouse/commit/82dadd468f97406f653d102b089582d8975926dc))
* recheck app update when cached version is stale ([a160f4a](https://github.com/YiChenElina/treehouse/commit/a160f4ad8c8576bac14a748ff837b56559bdfc1f))
* **return:** refuse to reset a worktree that still has live writers ([#103](https://github.com/YiChenElina/treehouse/issues/103)) ([339f810](https://github.com/YiChenElina/treehouse/commit/339f81070e32c6df83c4269ece48eefc133d9b9d))
* **shell:** start supported user shells as interactive login sessions ([#120](https://github.com/YiChenElina/treehouse/issues/120)) ([03e54ac](https://github.com/YiChenElina/treehouse/commit/03e54ac7c6f1fb6f68522bea13d728e3392b1455))
* shorter version display ([3751f43](https://github.com/YiChenElina/treehouse/commit/3751f433eaa999861467f38389361ef13ac0e6a0))
* update repository URLs ([9ccfe3d](https://github.com/YiChenElina/treehouse/commit/9ccfe3d0d0df9e564e058fb3925bc9efbda7bfd7))
* update vendor hash handling in workflow ([b985b41](https://github.com/YiChenElina/treehouse/commit/b985b41637606e9793267e6312c4b658dcc970e7))
* **update:** refuse self-update and silence the notice in the Nix store ([#180](https://github.com/YiChenElina/treehouse/issues/180)) ([f95c67b](https://github.com/YiChenElina/treehouse/commit/f95c67bb6df6ca2a6a593ddf89ed37bcf2b83784))
* **updater:** keep update-check cache fresh when install is up to date ([#213](https://github.com/YiChenElina/treehouse/issues/213)) ([a5d927f](https://github.com/YiChenElina/treehouse/commit/a5d927f744afbcfd7eb0160e96373597637502b8))
* **updater:** replace a running Windows exe without a fixed .old backup ([#121](https://github.com/YiChenElina/treehouse/issues/121)) ([b91092d](https://github.com/YiChenElina/treehouse/commit/b91092d10f900b29c0ca5f92c376eeb68938557a))
* use remote URL for pool hash for local repos ([176ff26](https://github.com/YiChenElina/treehouse/commit/176ff26b8fee49f04d90357c1c1a771e5bc48d18))
* **vcs:** check recovered HEAD containment with a single rev-list walk ([#164](https://github.com/YiChenElina/treehouse/issues/164)) ([0411fd1](https://github.com/YiChenElina/treehouse/commit/0411fd1bd6b501b26283eb1534f2fb34fcd89889))
* **vcs:** move HEAD through a git transaction on reftable repositories ([#175](https://github.com/YiChenElina/treehouse/issues/175)) ([95ce997](https://github.com/YiChenElina/treehouse/commit/95ce9974d5aa1bef603ea279d8af2b6ba68efbf5)), closes [#174](https://github.com/YiChenElina/treehouse/issues/174)
* **vcs:** pin submodule.recurse=false in git runners ([#177](https://github.com/YiChenElina/treehouse/issues/177)) ([2eceeeb](https://github.com/YiChenElina/treehouse/commit/2eceeebe782d54f856ff7783a2de2c5a1c79d5ed))
* **vcs:** recover stale HEAD.lock left by interrupted worktree reset ([#178](https://github.com/YiChenElina/treehouse/issues/178)) ([cf8d58c](https://github.com/YiChenElina/treehouse/commit/cf8d58cdbe91698cde8d019a9c6b703b7ad2da52))
* windows test failure ([80b4285](https://github.com/YiChenElina/treehouse/commit/80b4285032133cc72b7c9c44d7de3cdb06f44a02))

## [3.1.8](https://github.com/kunchenguid/treehouse/compare/v3.1.7...v3.1.8) (2026-10-30)


### Bug Fixes

* **pool:** guard against invalid worktree registrations ([#200](https://github.com/kunchenguid/treehouse/issues/200)) ([bf61797](https://github.com/kunchenguid/treehouse/commit/bf61797bb80a0b1169dbb736e43111181a7ef472))
* **vcs:** recover stale HEAD.lock left by interrupted worktree reset ([#178](https://github.com/kunchenguid/treehouse/issues/178)) ([986b4b7](https://github.com/kunchenguid/treehouse/commit/986b4b735fd9c20b02dc9ab48311a79344247943))

## [3.1.7](https://github.com/kunchenguid/treehouse/compare/v3.1.6...v3.1.7) (2026-10-26)


### Bug Fixes

* **installer:** resolve latest release without GitHub API ([#197](https://github.com/kunchenguid/treehouse/issues/197)) ([7372295](https://github.com/kunchenguid/treehouse/commit/73722955948dd402e0245b65dd9e5418b7970112))
* **pool:** stop get from deregistering live slots it cannot see ([#198](https://github.com/kunchenguid/treehouse/issues/198)) ([4acb9e4](https://github.com/kunchenguid/treehouse/commit/4acb9e4bc1d78d9aeb69358cd5ff7d1b375a3a1f)), closes [#194](https://github.com/kunchenguid/treehouse/issues/194)

## [3.1.6](https://github.com/kunchenguid/treehouse/compare/v3.1.5...v3.1.6) (2026-10-24)


### Bug Fixes

* **vcs:** move HEAD through a git transaction on reftable repositories ([#175](https://github.com/kunchenguid/treehouse/issues/175)) ([f389758](https://github.com/kunchenguid/treehouse/commit/f389758894dc2480801f3151ac272e8a3b7920e1)), closes [#174](https://github.com/kunchenguid/treehouse/issues/174)

## [3.1.5](https://github.com/kunchenguid/treehouse/compare/v3.1.4...v3.1.5) (2026-10-20)


### Bug Fixes

* **pool:** reclaim empty leftover slot directories on get ([#186](https://github.com/kunchenguid/treehouse/issues/186)) ([03c12c2](https://github.com/kunchenguid/treehouse/commit/03c12c2847f2fa347e98e0a2e382fbde40a60da0))

## [3.1.4](https://github.com/kunchenguid/treehouse/compare/v3.1.3...v3.1.4) (2026-10-15)


### Bug Fixes

* **nix:** drop x86_64-darwin and update flake.lock ([#182](https://github.com/kunchenguid/treehouse/issues/182)) ([2a93409](https://github.com/kunchenguid/treehouse/commit/2a934095cc791845f4b689ce9a5379df6d20df39))
* **update:** refuse self-update and silence the notice in the Nix store ([#180](https://github.com/kunchenguid/treehouse/issues/180)) ([93a18da](https://github.com/kunchenguid/treehouse/commit/93a18dabcf5ad46bf243492912865d65ef0977dd))

## [3.1.3](https://github.com/kunchenguid/treehouse/compare/v3.1.2...v3.1.3) (2026-10-12)


### Bug Fixes

* **vcs:** pin submodule.recurse=false in git runners ([#177](https://github.com/kunchenguid/treehouse/issues/177)) ([d40678e](https://github.com/kunchenguid/treehouse/commit/d40678e3b88ac638c4c05ccdfd96082c1aa1648a))

## [3.1.2](https://github.com/kunchenguid/treehouse/compare/v3.1.1...v3.1.2) (2026-10-02)


### Bug Fixes

* add /v3 major version suffix to module path ([#167](https://github.com/kunchenguid/treehouse/issues/167)) ([2b481be](https://github.com/kunchenguid/treehouse/commit/2b481beda1bac61669b6435ac8cae2f58be5f36e))

## [3.1.1](https://github.com/kunchenguid/treehouse/compare/v3.1.0...v3.1.1) (2026-09-30)


### Bug Fixes

* **vcs:** check recovered HEAD containment with a single rev-list walk ([#164](https://github.com/kunchenguid/treehouse/issues/164)) ([cb7fb26](https://github.com/kunchenguid/treehouse/commit/cb7fb264d138da9e6f0234d7e19aa42239413268))

## [3.1.0](https://github.com/kunchenguid/treehouse/compare/v3.0.1...v3.1.0) (2026-09-26)


### Features

* **pool:** automatically free safe recovered slots ([#159](https://github.com/kunchenguid/treehouse/issues/159)) ([d1f9167](https://github.com/kunchenguid/treehouse/commit/d1f91675d956e8619d45b102c209fe3e612c007a))

## [3.0.1](https://github.com/kunchenguid/treehouse/compare/v3.0.0...v3.0.1) (2026-09-26)


### Bug Fixes

* **pool:** adopt pre-3.0 state instead of quarantining it as recovered ([#156](https://github.com/kunchenguid/treehouse/issues/156)) ([706ae59](https://github.com/kunchenguid/treehouse/commit/706ae5932b13a355db5698486042f0b897eea247))

## [3.0.0](https://github.com/kunchenguid/treehouse/compare/v2.3.0...v3.0.0) (2026-09-25)


### ⚠ BREAKING CHANGES

* **cmd:** `treehouse return` now exits 3, not 0, when it leaves a dirty worktree in place, and `treehouse get` does the same when its subshell exits leaving one dirty. Callers that read exit 0 as "the slot was released" were reading the bug this fixes; scripts under `set -e`, or using `treehouse return "$p" && next-step`, will now stop or branch differently at a dirty abort. Pass --force to clean and return, or treat exit 3 as "not returned".

### Features

* add Nix package manager install support ([#113](https://github.com/kunchenguid/treehouse/issues/113)) ([4307a30](https://github.com/kunchenguid/treehouse/commit/4307a30f6d18457200dbd15954a56d75749454b8))
* add opt-in branch creation to treehouse get ([#150](https://github.com/kunchenguid/treehouse/issues/150)) ([e4f59d1](https://github.com/kunchenguid/treehouse/commit/e4f59d10b872eb8d191ef16ccfb073b505a262e2))
* add per-acquisition file seeding manifests ([#131](https://github.com/kunchenguid/treehouse/issues/131)) ([67c9f2f](https://github.com/kunchenguid/treehouse/commit/67c9f2fd5e662321b3481255ffa633540d5d793e))
* **cmd:** report checked-out branches in status ([#134](https://github.com/kunchenguid/treehouse/issues/134)) ([ee8652b](https://github.com/kunchenguid/treehouse/commit/ee8652b8464ae1d673053a627e7dad75ac2f3406))
* **cmd:** return a worktree by name and add return --all ([#143](https://github.com/kunchenguid/treehouse/issues/143)) ([99f4db2](https://github.com/kunchenguid/treehouse/commit/99f4db2bbeececc1e6f136a88f79002e5a707174))
* **fileclone:** add opt-in APFS sharing for fresh Git worktrees ([#153](https://github.com/kunchenguid/treehouse/issues/153)) ([438e9c1](https://github.com/kunchenguid/treehouse/commit/438e9c17d29632dd2c17765225c11de1086d6aad))
* **pool:** add lease command to durably lease an existing worktree ([#128](https://github.com/kunchenguid/treehouse/issues/128)) ([b227e59](https://github.com/kunchenguid/treehouse/commit/b227e59cf73fd15d69f00b580da0f5bee6b38fce))
* **pool:** make where a new pool worktree is placed configurable ([#140](https://github.com/kunchenguid/treehouse/issues/140)) ([6d33753](https://github.com/kunchenguid/treehouse/commit/6d33753e94ac3ddf08d7953f3e200ba9bb8b00d5))
* **pool:** opt-in unique worktree directory names for get ([#126](https://github.com/kunchenguid/treehouse/issues/126)) ([cee9ea1](https://github.com/kunchenguid/treehouse/commit/cee9ea11337afea0e5e1431317b81200d4e8bd18))
* **pool:** seed ignored files from .worktreeinclude ([#129](https://github.com/kunchenguid/treehouse/issues/129)) ([0e87c62](https://github.com/kunchenguid/treehouse/commit/0e87c62b0494fd08bc5df230797cfb44a10dd814))
* **pool:** support configurable base branch for get ([#119](https://github.com/kunchenguid/treehouse/issues/119)) ([c98e9de](https://github.com/kunchenguid/treehouse/commit/c98e9de0a8ad85d9551ccce85ecd96c8b9a8dff5))


### Bug Fixes

* **cmd:** exit non-zero when a dirty worktree is not returned ([#138](https://github.com/kunchenguid/treehouse/issues/138)) ([e57daab](https://github.com/kunchenguid/treehouse/commit/e57daab3e0c038750d251c779d1c3e294156fa7f))
* **cmd:** paste-safe dirty non-TTY return --force hints ([#122](https://github.com/kunchenguid/treehouse/issues/122)) ([59762c9](https://github.com/kunchenguid/treehouse/commit/59762c9dd545cca29517e6b7333ec5a23e67ee85))
* **config:** warn when repository hooks are ignored ([#141](https://github.com/kunchenguid/treehouse/issues/141)) ([8e3ceff](https://github.com/kunchenguid/treehouse/commit/8e3ceffb090d335ea459fa5bd53754ac3a87b6b4))
* pin nix-build to flake-locked nixpkgs and extract package.nix ([#135](https://github.com/kunchenguid/treehouse/issues/135)) ([30723fc](https://github.com/kunchenguid/treehouse/commit/30723fc0baa2ce05969c96dd245a163333945596))
* **pool:** let prune and destroy reclaim worktrees from other clones in a shared pool ([#146](https://github.com/kunchenguid/treehouse/issues/146)) ([94c092f](https://github.com/kunchenguid/treehouse/commit/94c092f511259c21dffb7466feb9048e29913176))
* **pool:** report only the processes return would terminate in status ([#139](https://github.com/kunchenguid/treehouse/issues/139)) ([af57b33](https://github.com/kunchenguid/treehouse/commit/af57b33ff8a80b3b1b476b3f060677a3271201a5))
* **pool:** reuse a pooled worktree only for the clone that owns it ([#145](https://github.com/kunchenguid/treehouse/issues/145)) ([1185dc6](https://github.com/kunchenguid/treehouse/commit/1185dc6cc50e1b66ef5c74b8ac677a6251258abc))
* **shell:** start supported user shells as interactive login sessions ([#120](https://github.com/kunchenguid/treehouse/issues/120)) ([db06078](https://github.com/kunchenguid/treehouse/commit/db06078c6f5569e539b8cdb7703f38fdefe06382))
* **updater:** replace a running Windows exe without a fixed .old backup ([#121](https://github.com/kunchenguid/treehouse/issues/121)) ([bdbd0f8](https://github.com/kunchenguid/treehouse/commit/bdbd0f89164ba87cda5d48b53dfb3e04836dc6f7))

## [2.3.0](https://github.com/kunchenguid/treehouse/compare/v2.2.1...v2.3.0) (2026-08-21)


### Features

* **vcs:** add opt-in Jujutsu (jj) workspace backend behind a VCS seam ([#100](https://github.com/kunchenguid/treehouse/issues/100)) ([a2e554c](https://github.com/kunchenguid/treehouse/commit/a2e554c15e0c8de0e8cbc0e45549acc59f6b97f9))
* **vcs:** slot-flavor dispatch, flavor-aware acquire, and markerless fail-closed hardening ([#110](https://github.com/kunchenguid/treehouse/issues/110)) ([c88b53e](https://github.com/kunchenguid/treehouse/commit/c88b53ef6149054435fd375806117dfcd8371a0d))


### Bug Fixes

* **ci:** make update-vendor-hash fork-aware for checkout and push ([#105](https://github.com/kunchenguid/treehouse/issues/105)) ([6c40205](https://github.com/kunchenguid/treehouse/commit/6c40205c69855998ed2fac19d3c75751b504243a))
* **get:** skip reclaiming a pool slot that holds unlanded work ([#104](https://github.com/kunchenguid/treehouse/issues/104)) ([04d8725](https://github.com/kunchenguid/treehouse/commit/04d87252f918dc3942318817b74413bf55f5b3eb))
* **process:** wait for SIGKILLed processes to be reaped before return runs git ([#102](https://github.com/kunchenguid/treehouse/issues/102)) ([664adf8](https://github.com/kunchenguid/treehouse/commit/664adf81e4a427080449aa8e4b76b53cc54f8a24))

## [2.2.1](https://github.com/kunchenguid/treehouse/compare/v2.2.0...v2.2.1) (2026-08-21)


### Bug Fixes

* **return:** refuse to reset a worktree that still has live writers ([#103](https://github.com/kunchenguid/treehouse/issues/103)) ([978da87](https://github.com/kunchenguid/treehouse/commit/978da8750da4f6faebbef90ccdb23aaac6211118))

## [2.2.0](https://github.com/kunchenguid/treehouse/compare/v2.1.1...v2.2.0) (2026-08-19)


### Features

* add --root flag and TREEHOUSE_ROOT env for the worktree root ([#93](https://github.com/kunchenguid/treehouse/issues/93)) ([5e3d282](https://github.com/kunchenguid/treehouse/commit/5e3d282592dfef5e60a5027797aa917f08c6cbf0))
* add no-fetch worktree acquisition ([164d903](https://github.com/kunchenguid/treehouse/commit/164d9036569a406d664f988f064c6a58eea1a645))


### Bug Fixes

* **cmd:** resolve main repo root for pool commands run inside a worktree ([#51](https://github.com/kunchenguid/treehouse/issues/51)) ([3fcd637](https://github.com/kunchenguid/treehouse/commit/3fcd63771a6368fa357a9a4079a9b6e242202dcb))
* detect squash-merged worktrees ([#88](https://github.com/kunchenguid/treehouse/issues/88)) ([a651776](https://github.com/kunchenguid/treehouse/commit/a651776a47a2911d260c55472ccdfc5f6a3aeaf8))
* ignore in-project pool via .git/info/exclude ([fdb3f99](https://github.com/kunchenguid/treehouse/commit/fdb3f99ba1c7c6d24db7efbcbb569a61f6535489))
* **pool:** prune stale worktree registrations before adding in get ([844acc4](https://github.com/kunchenguid/treehouse/commit/844acc4d1d7d8078f1110295689d94853a921dd7)), closes [#31](https://github.com/kunchenguid/treehouse/issues/31)

## [2.1.1](https://github.com/kunchenguid/treehouse/compare/v2.1.0...v2.1.1) (2026-07-31)


### Bug Fixes

* **ci:** suppress pull_request runs on release-please PRs ([#77](https://github.com/kunchenguid/treehouse/issues/77)) ([da7eda2](https://github.com/kunchenguid/treehouse/commit/da7eda26e5f26e0a1bf87a0d67e7553d72952cdf))

## [2.1.0](https://github.com/kunchenguid/treehouse/compare/v2.0.1...v2.1.0) (2026-07-20)


### Features

* **pool:** add stable lease identities ([#68](https://github.com/kunchenguid/treehouse/issues/68)) ([e914cca](https://github.com/kunchenguid/treehouse/commit/e914cca93693be4c47e0a4df1bf7439afd5e820a))

## [2.0.1](https://github.com/kunchenguid/treehouse/compare/v2.0.0...v2.0.1) (2026-07-14)


### Bug Fixes

* **pool:** make state persistence atomic and recoverable ([#55](https://github.com/kunchenguid/treehouse/issues/55)) ([c76015d](https://github.com/kunchenguid/treehouse/commit/c76015d914e8ae7068c024c68c58860e10e8ee52))

## [2.0.0](https://github.com/kunchenguid/treehouse/compare/v1.8.0...v2.0.0) (2026-06-24)


### ⚠ BREAKING CHANGES

* **cmd:** the `treehouse destroy --force` flag is removed. Replace it with the specific --include-unlanded / --include-in-use / --include-leased flag(s) for the risk you intend to override, plus --yes, and pass an explicit pool path to --all.

### Features

* **cmd:** make destroy safe by default ([#37](https://github.com/kunchenguid/treehouse/issues/37)) ([0190382](https://github.com/kunchenguid/treehouse/commit/0190382c6f3b95025667b5b01e688e779bf3c516))

## [1.8.0](https://github.com/kunchenguid/treehouse/compare/v1.7.0...v1.8.0) (2026-06-22)


### Features

* **pool:** add durable worktree leases ([#35](https://github.com/kunchenguid/treehouse/issues/35)) ([97d6708](https://github.com/kunchenguid/treehouse/commit/97d67089ea55cba166c3f4d5332e9a7a09206057))

## [1.7.0](https://github.com/kunchenguid/treehouse/compare/v1.6.0...v1.7.0) (2026-06-20)


### Features

* **pool:** classify orphaned worktrees during prune ([#28](https://github.com/kunchenguid/treehouse/issues/28)) ([836044f](https://github.com/kunchenguid/treehouse/commit/836044f85e992d2fd65969dca387704998c144b6))

## [1.6.0](https://github.com/kunchenguid/treehouse/compare/v1.5.0...v1.6.0) (2026-06-20)


### Features

* **cmd:** add global prune mode ([#26](https://github.com/kunchenguid/treehouse/issues/26)) ([6de3a91](https://github.com/kunchenguid/treehouse/commit/6de3a9150453cc5cf5fb4e95627788551adae66c))

## [1.5.0](https://github.com/kunchenguid/treehouse/compare/v1.4.0...v1.5.0) (2026-06-19)


### Features

* **prune:** add safe stale worktree pruning ([#24](https://github.com/kunchenguid/treehouse/issues/24)) ([3395c20](https://github.com/kunchenguid/treehouse/commit/3395c20e41dbb563e3437c4a0a5e031ce042ca2a))

## [1.4.0](https://github.com/kunchenguid/treehouse/compare/v1.3.2...v1.4.0) (2026-05-15)


### Features

* **pool:** add user lifecycle hooks ([#22](https://github.com/kunchenguid/treehouse/issues/22)) ([9c70d0b](https://github.com/kunchenguid/treehouse/commit/9c70d0b73c6ca1c1783828f3e9d215612993a3b4))

## [1.3.2](https://github.com/kunchenguid/treehouse/compare/v1.3.1...v1.3.2) (2026-05-02)


### Bug Fixes

* **cmd:** detach worktrees before pool reuse ([#19](https://github.com/kunchenguid/treehouse/issues/19)) ([0d849a3](https://github.com/kunchenguid/treehouse/commit/0d849a3b82a8647f507b1e2f186dc041c930fe35))

## [1.3.1](https://github.com/kunchenguid/treehouse/compare/v1.3.0...v1.3.1) (2026-04-16)


### Bug Fixes

* **process:** safely clean up lingering worktree processes ([#17](https://github.com/kunchenguid/treehouse/issues/17)) ([c1e443d](https://github.com/kunchenguid/treehouse/commit/c1e443de639d3bf5a867e71f218153c4816c78ef))

## [1.3.0](https://github.com/kunchenguid/treehouse/compare/v1.2.1...v1.3.0) (2026-04-04)


### Features

* **nix:** add flake.nix and flake.lock ([#15](https://github.com/kunchenguid/treehouse/issues/15)) ([500d2f9](https://github.com/kunchenguid/treehouse/commit/500d2f9e26429d02e8378142556af8ad9be8cbd0))


### Bug Fixes

* update vendor hash handling in workflow ([fe692a5](https://github.com/kunchenguid/treehouse/commit/fe692a5fdce020a003581abece3d7eacf88dfb03))

## [1.2.1](https://github.com/kunchenguid/treehouse/compare/v1.2.0...v1.2.1) (2026-03-21)


### Bug Fixes

* use remote URL for pool hash for local repos ([7b13a4d](https://github.com/kunchenguid/treehouse/commit/7b13a4dd52dbef7270cd1535575e1a0610d8d296))

## [1.2.0](https://github.com/kunchenguid/treehouse/compare/v1.1.5...v1.2.0) (2026-03-17)


### Features

* **config:** add configurable root for pool directory ([#12](https://github.com/kunchenguid/treehouse/issues/12)) ([0bc1378](https://github.com/kunchenguid/treehouse/commit/0bc1378b758ac93bb4ca430a942e87a5c3b8f020))

## [1.1.5](https://github.com/kunchenguid/treehouse/compare/v1.1.4...v1.1.5) (2026-03-16)


### Bug Fixes

* update repository URLs ([b9d1fda](https://github.com/kunchenguid/treehouse/commit/b9d1fda8f919411002e8d5119e35693e7a97fbbe))

## [1.1.4](https://github.com/kunchenguid/treehouse/compare/v1.1.3...v1.1.4) (2026-03-15)


### Bug Fixes

* app update permission error ([0559e99](https://github.com/kunchenguid/treehouse/commit/0559e99680c8d1f0a99f969c9fdf5407e4027aa3))

## [1.1.3](https://github.com/kunchenguid/treehouse/compare/v1.1.2...v1.1.3) (2026-03-15)


### Bug Fixes

* recheck app update when cached version is stale ([21d93e2](https://github.com/kunchenguid/treehouse/commit/21d93e2e36eb3948623e21a6e92c520bae476da9))

## [1.1.2](https://github.com/kunchenguid/treehouse/compare/v1.1.1...v1.1.2) (2026-03-15)


### Bug Fixes

* shorter version display ([9c51b35](https://github.com/kunchenguid/treehouse/commit/9c51b35fdb34cc1230d14c6695cd32f04345cf9b))

## [1.1.1](https://github.com/kunchenguid/treehouse/compare/v1.1.0...v1.1.1) (2026-03-15)


### Bug Fixes

* install under ~/.local/bin when in PATH ([08bb5b6](https://github.com/kunchenguid/treehouse/commit/08bb5b6ec2fa91d2f9e426164cd3313d90812918))

## [1.1.0](https://github.com/kunchenguid/treehouse/compare/v1.0.2...v1.1.0) (2026-03-15)


### Features

* **status:** show current worktree status ([75b24a0](https://github.com/kunchenguid/treehouse/commit/75b24a0b8a0fe2ea4ed88e8a28288c529403e951))
* use latest default branch for worktree ([df3ee7b](https://github.com/kunchenguid/treehouse/commit/df3ee7b364aab64e1d7099422815ebeb43dc6c58))

## [1.0.2](https://github.com/kunchenguid/treehouse/compare/v1.0.1...v1.0.2) (2026-03-15)


### Bug Fixes

* **cli:** expose version flag and set rootCmd.Version ([ac84c4a](https://github.com/kunchenguid/treehouse/commit/ac84c4a38c72b75a9fe633e138b50aaf66d20e26))
* windows test failure ([4e24e5f](https://github.com/kunchenguid/treehouse/commit/4e24e5ff502e502f657bb417ea74a44012a28eb8))

## [1.0.1](https://github.com/kunchenguid/treehouse/compare/v1.0.0...v1.0.1) (2026-03-14)


### Bug Fixes

* CI failures ([d744564](https://github.com/kunchenguid/treehouse/commit/d744564529cad1975c78a29b2b8ed4d61d529977))

## 1.0.0 (2026-03-14)


### Features

* initial project setup ([bfc295d](https://github.com/kunchenguid/treehouse/commit/bfc295dd52e0452b5a69ea2642864449380d54b5))
