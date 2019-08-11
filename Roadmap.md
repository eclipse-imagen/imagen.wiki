This page covers the scope and activities for upcoming ImageN releases. This is a community led project and we very much welcome your participation.

This page is focused on planned activities. Feature requests and new ideas are restricted to the issue tracker. Our experience shows that listing ideas on a roadmap discourages participation and leads to disappointment.

* [Eclipse ImageN 0.4.0](#eclipse-imagen-040) Restructure project as ImageN, confirming everything compiles so we do not miss anything.
* [Eclipse ImageN 0.5.0](#eclipse-imagen-050) Release packaging confirming library functions.
* [Eclipse ImageN 0.6.0](#eclipse-imagen-060) A dropin replacement for Java Advanced Imaging API allowing projects to migrate and test by replacing package names.
* [Eclipse ImageN 0.7.0](#eclipse-imagen-070) Address outdated functionality.
* [Eclipse ImageN 0.9.0](#eclipse-imagen-080) Set up clear deprecations for projects migrating to ImageN.
* [Eclipse ImageN 1.0.0](#eclipse-imagen-100) Initial Eclipse ImageN release.

If an item is marked *tentative* it is an invitation to collaborate on the feature, do not plan around the feature being available.

# Eclipse ImageN 0.4.0

*Restructure project as ImageN, confirming everything compiles so we do not miss anything.*

* [x] Restructure LocationTech Raster Processing Engine to Eclipse ImageN
      
  * [x] restructure review
  * [x] name approved
  * [x] license approved
  * [x] change to Apache License v 2.0
  * [x] project page updated
  * [x] project documentation
  * [ ] mailing list
  * [x] CQ19766 submitted
  * [ ] CQ19766 code approved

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
  * [ ] Documentation migration (see table below)
  * [x] CQ19766 submitted
  * [x] CQ19766 demos approved
  * [x] CQ19766 tutorial approved
  * [x] CQ19766 tutorial provide replacement images
  * [x] CQ19766 documentation approved

Documentation progress (`x` done, `-` in progress, ` ` no progress):

| chapter                 | markdown | links   | ImageN  | figures | tables | listings | API |
| ----------------------- | -------- | ------- | ------- | ------- | ------ | -------  | --- |
| preface                 | x        | x       | x       | -       | -      | -        | x   |
| introduction            | x        | x       | x       | -       | -      | x        | -   |
| j2d-concepts            | x        | x       | x       | x       | x      | x        | x   |
| programming environment | x        | x       | x       | x       | x      | x        | x   |
| acquisition             | x        |         |         |         |        |          |     |
| color                   | x        |         |         |         |        |          |     |
| image-manipulation      | x        |         |         |         |        |          |     |
| image-enhancement       | -        |         |         |         |        |          |     |
| geom-image-manip.       | -        |         |         |         |        |          |     |
| analysis                | -        |         |         |         |        |          |     |
| graphics                | -        |         |         |         |        |          |     |
| properties              | -        |         |         |         |        |          |     |
| client-server           | -        |         |         |         |        |          |     |
| encoding                | -        |         |         |         |        |          |     |
| extending               | -        |         |         |         |        |          |     |
| examples                | -        |         |         |         |        |          |     |
| api-summary             | -        |         |         |         |        |          |     |
| codec                   | -        |         |         |         |        |          |     |

# Eclipse ImageN 0.5.0

*Release packaging confirming library functions.*

* [ ] Remove Java Extension support (do not look up translations in jre/lib/folder)
* [ ] Tentative: Test case for each module, using demos as inspiration
* [ ] Restructure modules for effective distribution
  * [x] QA check exposure to split package restriction (yes codec and core share a package)
  * [ ] Tentative: If required use ServiceLocator to register operations across jars
* [ ] Tentative: Isolate codecs into Java 8 specific profile
  * [ ] Support OpenJDK 8 build
  * [ ] Support Java 11 build

# Eclipse ImageN 0.6.0

*A dropin replacement for Java Advanced Imaging API allowing projects to migrate and test by replacing package names.*

* [ ] Tentative: Acceptance testing from Oracle
* [ ] Testing on a branch of JAI-EXT, GeoTools, GeoWebCache, GeoServer

# Eclipse ImageN 0.7.0

*Address outdated functionality.*

* [ ] JAI-EXT improvements

  * [ ] Concurrent registry, using read write locks for improved performance over synchronized
  * [ ] Concurrent Tile Cache, isolate as separate module due to use of google cache concurrent.

* [ ] Tentative: Tile Cache using read write locks rather than synchronization

# Eclipse ImageN 0.8.0

*Set up clear deprecations for projects migrating to ImageN.*

* [ ] deprecate provided codecs, the ImageIO codecs included in JRE are recommended
* [ ] deprecate client-server RMI functionality, it is outdated.

# Eclipse ImageN 1.0.0

*Initial Eclipse ImageN release.*

* [ ] Tentative: Project Logo
* [ ] Eclipse Incubation

  * [ ] Release Review (review and feedback from Eclipse community)
  * [ ] IP changelog (which double checks "contributions" and license)