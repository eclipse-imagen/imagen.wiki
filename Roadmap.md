## Current Development

* The roadmap activity moved to https://github.com/orgs/eclipse-imagen/projects/1/views/1
* The project has reviewed funding as part of [GeoServer 3 Crowdfunding](http://geoserver.org/sponsor/gs3-crowdfunding) campaign, which has been successful.
  
  The result is a "milestone 1 deliverable" of ImageN 1.0 September 2025. The idea is to short cut the development
  timeframe by combining with the JAI-Ext project in order to have improved operators, better performance,
  and importantly test coverage for release.

## Roadmap Overview

This is a community led project and we very much welcome your participation.

This page is focused on planned activities. Feature requests and new ideas are restricted to the issue tracker. Our experience shows that listing ideas on a roadmap discourages participation and leads to disappointment.

* [Eclipse ImageN 0.4.0](#eclipse-imagen-040) Restructure project as ImageN, confirming everything compiles so we do not miss anything.
  
  Mix in the [JAI Extension project](https://github.com/geosolutions-it/jai-ext) operators, performance improvements, and test cases in order to stabilize library for release.

  Scheduled: 2025-Q3

* [Eclipse ImageN 0.9.0](#eclipse-imagen-090) Stablize API, changing JAI references to ImageN
  
  Scheduled: 2025-Q4

* [Eclipse ImageN 1.0.0](#eclipse-imagen-100) Initial Eclipse ImageN release.

  Scheduled: 2026-Q1

# Eclipse ImageN 0.4.0

Restructure project as ImageN, confirming everything compiles so we do not miss anything.

Scheduled 2025 Q3: https://github.com/eclipse-imagen/imagen/releases/tag/0.4.0 

# Priorities

* [x] Restructure LocationTech Raster Processing Engine to Eclipse ImageN
      
  * [x] restructure review
  * [x] name approved
  * [x] license approved
  * [x] change to Apache License v 2.0
  * [x] project page updated
  * [x] project documentation
  * [x] mailing list
  * [x] CQ19766 submitted
  * [x] CQ19766 code approved

* [x] Jekyell documentation build using *Just the Docs* theme.

  * [x] JAI to ImageN migration instructions
  * [x] Deploy on GitHub pages

* [x] Oracle contribution of Java Advanced Imaging (JAI) API. License and package changed.
  
  * [x] integrate with maven build
  * [x] CQ19681 submitted
  * [x] CQ19681 License approved
  * [x] CQ19681 code approved

* [x] Oracle contribution of tutorial, demos and documentation.
   
  * [x] License and package changed.
  * [x] integrated into maven build
  * [x] Initial documentation conversation to markdown using pandoc
  * [ ] [[Documentation migration]]
  * [x] CQ19766 submitted
  * [x] CQ19766 demos approved
  * [x] CQ19766 tutorial approved
  * [x] CQ19766 tutorial provide replacement images
  * [x] CQ19766 documentation approved

* [x] Maven Structure
  * [x] Restructure modules for effective distribution
  * [x] QA check exposure to split package restriction (yes codec and core share a package)
  * [x] Support Java 17 and Java 21 build
  * [x] A "legacy" replacement for Java Advanced Imaging API allowing projects to migrate and test by replacing package names.
        and running a migrate script.
  * [x] Testing on a branch of JAI-EXT, GeoTools, GeoWebCache, GeoServer

* [x] JAI-EXT Integration
  * [x] Operators with ROI and NoData support, and test coverage
  * [x] Concurrent registry, using read write locks for improved performance over synchronized
  * [x] Concurrent Tile Cache, isolate as separate module due to use of google cache concurrent.
  * [x] Tentative: Tile Cache using read write locks rather than synchronization

* [ ] Set up clear deprecations for projects migrating to ImageN
  * [x] isolate unsupported code into legacy module
  * [ ] deprecate provided codecs, the ImageIO codecs included in JRE are recommended
  * [x] Isolate deprecate client-server RMI functionality, it is outdated. 

* [x] Release 
  * [x] Tentative: Project Logo
  * [x] Migrate instrucitons
  * [x] Update documentation to describe JAI and JAI-Ext contributions
    [x] Jiffle User Guide
 
# Eclipse ImageN 0.9.0 

With scope established this is the first release of ImageN that will be used in production across ImageIO-Ext, GeoTools and GeoServer codebase. A series of point releases will clean up the API and docs over the course of development.

Scheduled 2025 Q4:

* [ ] Migrate references to JAI in classes and constants to ImageN
* [ ] Update documentation

# Eclipse ImageN 1.0.0

The initial full eclipse process release, once API and docs have been cleaned up over the course of 0.9.0 development above.

Scheduled for 2026 Q1:

* [ ] Eclipse Incubation

  * [ ] Release Review (review and feedback from Eclipse community)
  * [ ] IP changelog (which double checks "contributions" and license)

## Development Priorities

### Documentation Migration

Documentation progress (`x` done, `-` in progress, ` ` no progress):

| chapter                 | markdown | links   | ImageN  | figures | tables | listings | API |
| ----------------------- | -------- | ------- | ------- | ------- | ------ | -------  | --- |
| preface                 | x        | x       | x       | -       | -      | -        | x   |
| introduction            | x        | x       | x       | -       | -      | x        | -   |
| j2d-concepts            | x        | x       | x       | x       | x      | x        | x   |
| programming environment | x        | x       | x       | x       | x      | x        | x   |
| acquisition             | x        | x       | x       | x       | x      | x        | x   |
| color                   | x        | x       | x       | x       | x      | x        | x   |
| image-manipulation      | x        | x       | x       | x       | x      | x        | x   |
| image-enhancement       | x        | x       | x       | x       | x      | x        | x   |
| geom-image-manip.       | x        | x       | x       | x       | x      | x        | x   |
| analysis                | x        | x       | x       | x       | x      | x        | x   |
| graphics                | x        | x       | x       | x       | x      | x        | x   |
| properties              | x        | x       | x       | -       | x      | x        | x   |
| client-server           | x        | x       | x       | x       | x      | x        | x   |
| encoding                | x        | x       | x       | x       | x      | x        | x   |
| extending               |          |         |         |         |        |          | x   |
| examples                |          |         |         |         |        |          | -   |
| api-summary             |          |         |         |         |        |          | x   |
| codec                   |          |         |         |         |        |          | x   |
| jai-ext                 |          |         |         |         |        |          | x   |
| Jiffle DSL              | x        | x       | x       | x       | -      | x        | -   |
  