This page covers the scope and activities for upcoming ImageN releases. This is a community lead project and we very much welcome your participation.

This page is focused on planned activities, feature requests and new ideas are restricted to the issue tracker. Our experience shows that listing ideas on a roadmap discourages participation and leads to disappointment.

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
  * [ ] Deploy on GitHub pages

* [ ] Oracle contribution of Java Advanced Imaging (JAI) API. License and package changed.
  
  * [x] integrate with maven build
  * [x] CQ19681 submitted
  * [x] CQ19681 License approved
  * [ ] CQ19681 code approved

* [ ] Oracle contribution of tutorial, demos and documentation.
   
  * [x] License and package changed.
  * [x] integrated into maven build
  * [x] Initial documentation conversation to markdown using pandoc
  * [ ] Documentation migration (see table below)
  * [x] CQ19766 submitted
  * [x] CQ19766 demos approved
  * [ ] CQ19766 tutorial approved
  * [x] CQ19766 tutorial provide replacement images
  * [ ] CQ19766 documentation approved

Documentation progress (`x` done, `-` in progress, ` ` no progress):

| chapter                 | markdown | links   | ImageN  | figures | tables | listings | API |
| ----------------------- | -------- | ------- | ------- | ------- | ------ | -------  | --- |
| preface                 | x        | x       | x       |         |        |          | x   |
| introduction            | x        | x       | x       |         |        | x        |     |
| j2d-concepts            | x        |         | x       |         |        |          |     |
| programming environment | x        |         |         |         |        |          |     |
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

*A dropin replacement for Java Advanced Imaging API allowing projects to migrate and test by replacing package names.*

* [ ] Test case for each module, using demos as inspiration
* [ ] QA check exposure to split package restriction
* [ ] If required use ServiceLocator to register operations across jars
* [ ] restructure modules for effective distribution
* [ ] isolate codecs into Java 8 specific profile

# Eclipse ImageN 1.0.0

The initial release of ImageN is covered by the Eclipse Incubation process:

* [ ] Release Review, which double checks "contributions" and license