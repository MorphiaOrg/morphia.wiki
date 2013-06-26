# The Morphia Release Process

## Pre-Release

- Before any release (snapshot) or pre-release (like a release candidate) will be done.
- Follow the steps same as the Release, except
    - Don't announce on mongodb-announce

## Release

### Preparation
- Update all pom.xml files to new version (.100) + increment parent number
- Update java driver dependency (ex. 2.10.x)
- Update ReleaseNotes

### Deployment
- Upload new release to downloads
    - Add to featured
    - Remove featured from old version (including snapshots and RCs)
- Upload new release to Maven Central
    - <Include directions>

### Announcement
- Announce to be officially posted  on:
    - [morphia list](http://groups.google.com/group/morphia)
    - [mongodb-announce list](http://groups.google.com/group/mongodb-announce)