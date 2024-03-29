
## About your organization

[rOpenSci](https://ropensci.org/) is a community of developers, researchers, and data scientists who support open scientific practices through developing technical and community infrastructure, a large library of community-driven software packages for scientific data workflows, a software peer-review process, package development documentation, and programs for co-working and mentoring. We are a community-driven organization, with a core team of developers and a large group of contributors. rOpenSci was founded in 2011. We are a fiscally sponsored project of NumFOCUS, a 501(c)(3) nonprofit organization in the United States.

## About your project

In 2021, rOpenSci created R-universe (<https://r-universe.dev>), a platform for building, testing, distributing and discovering R packages. This platform enables developers to host a collection of packages, referred to as “universes,” backed by git repositories. It provides no-setup continuous integration, testing and building for packages across all operating systems, including WASM compilation for software run in the browser. Users can install packages, including development versions, from R-universe with no need to compile. It also features automatically built, interconnected documentation, analytics for projects and maintainers, a comprehensive API, and more.

R-universe serves as a testing ground for developers prior to submitting to other repositories, a primary distribution channel for an organization's software, and platform in which communities can create collective repositories that experiment with new standards, participation and publishing criteria.

In addition to supporting packages at various stages of development, R-universe seamlessly incorporates packages from established ecosystems such as CRAN and Bioconductor, creating a cohesive platform for navigating the entire R package landscape. Currently, the system is tracks, builds, and tests over 24,000 packages by 12,000 maintainers and 21,000 contributors.

## Your project's problem

Although the R-universe project has been broadly adopted by developers, users, and [organizations](https://r-universe.dev/organizations/), our development has outpaced our documentation. It remains difficult for developers to discover and make use of all its features because the documentation is fragmented: We have a [project page on our organization’s website](https://ropensci.org/r-universe/) that is provides a broad overview, [various technical notes](https://ropensci.org/tags/r-universe/) about individual feature releases, an ad-hoc list of [frequently asked questions on a project’s GitHub README](https://github.com/r-universe-org/help?tab=readme-ov-file#questions-bugs-and-discussions), and a GitHub discussion board. We have found even advanced users often do not know about key features or use cases. We aim to create a comprehensive, central documentation site for developers and users, disambiguate the different sources of information, and provide infrastructure and a process to more easily maintain documentation in the future.

## Your project's scope

Under the Google of Season of Docs, we aim to:

-   Create a website built with Quarto on GitHub, with comprehensive navigation and search capabilities. Both Quarto and GitHub are widespread in the R community and this would facilitate community contribution and sustainability.
-   Create an organizational structure for the documentation around key concepts: “Why publish your package on R-universe”, “Why use R-universe to search and install packages“, “Get Started (set up your universe)”, “Handling package dependencies”, “Handling universe metadata”, etc. Target two main audiences, developers who publish packages, and users who install packages from R-universe.
-   Consolidate and standardize content currently distributed across different sites: the multiple R-universe GitHub repository READMEs, the list of frequently asked questions, and feature descriptions and how-tos published as blog posts.
-   Identify features and components under-documented in these sources and expand their documentation sections.
-   Comprehensively cross-link this core documentation with R-universe landing page, the rOpenSci website, R-universe repositories, wikis, and discussion fora. Direct readers to appropriate resources for help and filing issues.
-   Document how to contribute to the project, including contributing additional documentation.
-   Create a CI/CD pipeline for previewing docs site contributions.
-   Incorporate anonymized traffic analytics into the site.
-   Conduct usability interviews with R research software developers, using their feedback to improve the documentation.
-   Publish a blog post announcing the new website officially.

## How will we measure success?

-   We first measure success by meeting key project deliverables:
    -   Website structure, CI, and preview pipeline complete
    -   Documentation outline complete
    -   Topics ported and rewritten from each of READMEs, blog posts, and FAQs
    -   Missing topics identified and content written
    -   Interviews complete
    -   Site launched
-   Second, we will measure success through increased adoption:
    -   We expect to see an increase in custom package registries created. Currently R-universe has approximately 650 custom registries. We will measure the rate of new registry creation for an increase after the documentation is published.
    -   We expect an increase in the rate of usage, as measured by package installations from R-universe repositories, which we are able to track via download metrics.
-   Third, we will measure success through usage of the documentation. We expect a larger portion of traffic to R-Universe pages to come from the new documentation site than the current scattered documentation sources.
-   Finally, we will measure success by contribution. We will count the rate of user contributions to the documentation site and compare it to user contribution to the current scattered resources (which are all under open GitHub repositories, as well).

## Timeline

-   April-May 2024: creation of the Quarto website, populated with FAQ content.
-   July-September 2024: transfer of content from technical notes, new content creation.
-   October 2024: interviews with at least 3 beta-testers of documentation.
-   November 2024: blog post about the website, project wrap-up.

## Budget

| Item                                          | Amount       |
|-----------------------------------------------|--------------|
| Technical writing and interviews              | \$9,600      |
| Review of documentation by project developers | \$1,200      |
| Project oversight                             | \$1,200      |
| Fiscal Sponsor Overhead (NumFOCUS, 15%)       | \$1,800      |
| **Total**                                     | **\$13,800** |

## Additional information

***Previous experience with technical writers or documentation:*** Our candidate technical writer, [Maëlle Salmon](https://masalmon.eu/), has been contributor to the rOpenSci project for over 6 years, and is a prolific writer of documentation, particularly for the R developer community. Maëlle is the co-author and maintainer of the [rOpenSci package development guide](https://devguide.ropensci.org/), a widely adopted resource for reference and training. She is author of the [R-hub documentation website and blog](https://docs.r-hub.io/) and the [R-Ladies organizers guide](https://guide.rladies.org/), both written under documentation-support grants by the [R Consortium](https://www.r-consortium.org/) and delivered on time. She curates a monthly newsletter for software maintainers, and maintains the rOpenSci website and the tooling used to publish and update our documentation in multiple (human) languages. She is very familiar with the organization,. the R-universe project, and the target audience of the documentation.

Our organization also has a strong track record of developing project experience into case studies and further documentation, as GSoD requires. We transformed our experience building API clients into [a book on HTTP testing](https://books.ropensci.org/http-testing/), our annual unconference into a [guide for running community events](https://ropensci.org/blog/2017/11/17/unconf-sixtips/), and our project to maintain multilingual documentation into [a set of translation protocols](https://translationguide.ropensci.org/).

**Previous participation in Season of Docs, Google Summer of Code, or others**: rOpenSci participated in Google Summer of Code for the development of one of our [initial scientific database projects on accesssing biodiversity data](https://www.google-melange.com/archive/gsoc/2012/orgs/rproject/projects/vijaybarve.html).
