## About your organization

[rOpenSci](https://ropensci.org/) is a community of developers, researchers, and data scientists who support open scientific practices through developing technical and community project for automated building, testing, and dissemination of packages, a large library of community-driven software packages for scientific data workflows, a software peer-review process, package development documentation, and programs for co-working and mentoring. We are a community-driven organization, with a core team of developers and a large group of contributors. rOpenSci was founded in 2011. We are a fiscally sponsored project of NumFOCUS, a 501(c)(3) nonprofit organization in the United States.

## About your project

In 2021, rOpenSci introduced the R-universe project (https://r-universe.dev/search/) to offer infrastructure support to the R community. This platform enables users to host a collection of packages, referred to as a “universe”, from a list of Git repositories. Users can instantly access binaries for different platforms (including WASM compilation),  interconnected documentation, analytics for projects and maintainers, a comprehensive API, and more. In addition to supporting packages at various stages of development, R-universe seamlessly incorporates packages from established ecosystems such as CRAN and Bioconductor, creating a cohesive platform for navigating the entire R package landscape. Currently, the system is actively tracking development over 24,000 packages by 12,000 maintainers and 21,000 contributors. Notably, R-universe provides any software developer the ability to test and publish packages to WASM.  R-universe provides a platform in which communities can create collective repositories that experiment with new standards, participation and publishing criteria.

## Your project's problem

Although the R-universe projects has been broadly adopted, it remains difficult for R software developers new to the project to get onboarded as users, because the documentation is fragmented: a [project page on our organization’s website](https://ropensci.org/r-universe/) that is focused on the very big picture, [various technical notes](https://ropensci.org/tags/r-universe/) that are in turn focused on details, a disparate list of [frequently asked questions on a project’s GitHub README](https://github.com/r-universe-org/help?tab=readme-ov-file#questions-bugs-and-discussions), various answers in GitHub discussions.  We have found even advanced users often do not know about key features.
We aim to create a comprehensive, central documentation site for developers or users, disambiguate the different sources of information, and provide platform and process to more easily maintain documentation in the future.

## Your project's scope

- Create a website built with Quarto on GitHub as both Quarto and GitHub are widespread in the R community. This infrastructure would facilitate contributions from community members, and would allow for a functional website including search.
- Create of skeleton structure for the documentation website: “Why publish your package on R-universe”, “Why use R-universe to search and install packages“, “Get Started (set up your universe)”, “Handling package dependencies”, “Handling universe metadata”, etc.  Target two main audiences, developers who publish packages, and users who install packages from R-universe.
- Consolidate and standardize content distributed across repositories - multiple R-universe repo READMEs, a list of frequently asked questions, and feature descriptions and how-tos published as blog posts.
- Identify features and components under-documented in these sources and expand their documentation sections. 
- Document how to contribute to the project, including contributing additional documentation.
- Comprehensively cross-link this core documentation with R-universe landing page, the rOpenSci website, R-universe repositories, wikis, and discussion fora. Direct readers to appropriate resources for help and filing issues.
- Create a CI/CD pipeline for previewing docs site contributions.
- Beta-test this website with R research software developers, using their feedback to improve the documentation.
- Publish a blog post announcing the new website officially.

## How would we measure success?

- We first measure success by meeting key deliverables: a complete website, an archived FAQ list on GitHub.
- We’d expect to find more occurrences of installation instructions from R-universe in GitHub READMEs.
- We’d expect an uptick in creation of custom registries, and continuous activities in those. Currently R-universe has seen the creation of shy of 650 custom registries. We expect to see more of those.

## Timeline

- April-May 2024: creation of the Quarto website, populated with FAQ content.
- July-September 2024: transfer of content from technical notes, new content creation.
- October 2024: interviews with at least 3 beta-testers of documentation.
- November 2024: blog post about the website, project wrap-up.

## Budget

Includes time for docs creation, revisions by Jeroen and oversight by Noam.

## Additional information

Previous experience with technical writers or documentation:  Our candidate technical writer, Maëlle Salmon, has been an rOpenSci team member for more than 6 years. She is therefore very familiar with the organization and the developer community, in particular the R-universe project. Maëlle is the maintainer our [“package development guide”](https://devguide.ropensci.org/), a widely adopted resource for R package development standards and review practices. She furthermore has documentation experience in other projects, specifically she created the [R-hub documentation website and blog](https://docs.r-hub.io/),  and the [R-Ladies organizers guide](https://guide.rladies.org/), both funded similar small community grants and delivered on time. She curates a monthly newsletter for software maintainers. She regularly posts technical guidance on our blog and on other blogs (R-hub blog, her personal blog), and her posts are regularly featured as highlights in the community-curated R Weekly newsletter. Besides writing content, Maëlle maintains the rOpenSci website and the tooling used to maintain our documentation in multiple (human) languages. 

Previous participation in Season of Docs, Google Summer of Code, or others: rOpenSci participated in Google Summer of Code for the development of one of our[ initial scientific database projects on accesssing biodiversity data](https://www.google-melange.com/archive/gsoc/2012/orgs/rproject/projects/vijaybarve.html).

