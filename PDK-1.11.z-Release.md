# July 2019 Scheduled Monthly Release

### Target Release Date: 30 July, 2019

This is a scheduled monthly .Z release, meaning it should primarily contain bug fixes and enhancements to existing features. Any net-new feature code should utilize [feature flags](https://martinfowler.com/articles/feature-toggles.html).

Note: The following tickets are **tentatively** under consideration for this release. They are listed in rough priority order (per section). It is highly likely that **not everything on this list will make it into the release** and the priority is to make the release on the target date rather than complete every item on this list. Incomplete items will _generally_ roll over to the next scheduled monthly release.


## Bug Fixes

- [x] [PDK-1433: `pdk validate ruby` fails on macOS due to incorrect permissions in rubocop-i18n gem](https://tickets.puppetlabs.com/browse/PDK-1433)

## Enhancements

- [ ] [PDK-1360: Faster PDK Installs and Upgrades (Windows/MSI)](https://tickets.puppetlabs.com/browse/PDK-1360)
- [x] [PDK-1358: Add RHEL 8 to PDK packaging config and pipelines](https://tickets.puppetlabs.com/browse/PDK-1358)
- [ ] [PDK-1397: Add Fedora 30 as supported PDK platform](https://tickets.puppetlabs.com/browse/PDK-1397)
- [ ] [PDK-641: `pdk bundle exec` should pass through the terminal to childprocesses](https://tickets.puppetlabs.com/browse/PDK-641)
- [ ] [PDK-1047: Create missing test skeletons when converting a module](https://tickets.puppetlabs.com/browse/PDK-1047)
- [ ] [PDK-1363: Converting a module should apply with moduleroot_init templates](https://tickets.puppetlabs.com/browse/PDK-1363)
- [ ] [PDK-1394: rspec-puppet-facts: Add a way to globally set a facter version](https://tickets.puppetlabs.com/browse/PDK-1394)
- [ ] [PDK-1309: pdk build should sanitise file modes in the tarball](https://tickets.puppetlabs.com/browse/PDK-1309)
- [ ] [PDK-1366: Update metadata default operating system release versions](https://tickets.puppetlabs.com/browse/PDK-1366)

## Maintenance

- [ ] [PDK-687: Automate updating of facterdb](https://tickets.puppetlabs.com/browse/PDK-687)
- [ ] [PDK-1384: Review and merge Cri option defaults update PR](https://tickets.puppetlabs.com/browse/PDK-1384)