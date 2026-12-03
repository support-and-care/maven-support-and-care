---
month: November
year: 2026
excerpt: Tested Maven releases with ATR, added detail pages to SBOM Reporting, prepared Maven Surefire 3.7.0, and started a blog debunking myths about Maven.
contributors:
  - https://github.com/Bukama
  - https://github.com/Mayaleeeee
  - https://github.com/Ndacyayisenga-droid
  - https://github.com/marcphilipp
  - https://github.com/grobmeier
  - https://github.com/olamy
  - https://github.com/sebtiem
  - https://github.com/slawekjaranowski
---

# November 2026

## Work Package 1 — Security of the Supply Chain

- type: IMPROVEMENT
  text: Refine the SBOM Reporting frontend designs after team feedback; controls, states, and elevation
  link: https://github.com/support-and-care/sbom-reporting/issues/4
 
  text: Prepare configuration for ATR in Maven projects
  link: https://github.com/support-and-care/maven-support-and-care/issues/256#issuecomment-7359426482

- type: IMPROVEMENT
  text: Test releases with ATR; prepare and work on a POC project with Maven for ATR releases; update release documentation for Maven projects
  link: https://github.com/support-and-care/maven-support-and-care/issues/259#issuecomment-7359422872

- type: IMPROVEMENT
  text: Build the SBOM Reporting project detail page
  link: https://github.com/support-and-care/sbom-reporting/pull/43

- type: IMPROVEMENT
  text: Build the SBOM Reporting artifact detail page
  link: https://github.com/support-and-care/sbom-reporting/pull/53

- type: IMPROVEMENT
  text: Fix SBOM uploads to Dependency-Track by pointing the build workflow at the new API server and stop one failing project from cancelling all other SBOM jobs
  link: https://github.com/support-and-care/maven-sbom-deployment-workflow/pull/20

- type: IMPROVEMENT
  text: Build SBOMs only for Maven projects and retry transient Maven Central errors in the SBOM deployment workflow
  link: https://github.com/support-and-care/maven-sbom-deployment-workflow/pull/21

## Work Package 2 — Maintenance

- type: MAINTENANCE
  text: Prepare for Release of Maven Surefire 3.7.0 (using Junit platform only) to fix related issues. Related work issues and pull request links below
  link: https://github.com/support-and-care/maven-support-and-care/issues/246#issuecomment-7277949434

- type: MAINTENANCE
  text: Optimize execution when phases of same lifecycle are called
  link: https://github.com/support-and-care/maven-support-and-care/issues/252

## Work Package 3 — Modernization of Core Feature

- type: IMPROVEMENT
  text: Analysis of aggregation support in Maven
  link: https://github.com/support-and-care/maven-support-and-care/issues/267

## Work Package 4 — Documentation


- type: IMPROVEMENT
  text: Set up blog for articles about false statements about Maven
  link: https://github.com/support-and-care/doc-for-maven/pull/33

- type: IMPROVEMENT
  text: Write article about false statement "Maven is slow"
  link: https://github.com/support-and-care/doc-for-maven/pull/32

- type: IMPROVEMENT
  text: Frame the design questions for the Maven Plugin Catalogue kickoff
  link: https://github.com/support-and-care/doc-for-maven/issues/34
  
- type: DOCUMENTATION
  text: Write article "False statements about Maven: Do (not) use 'mvn clean install'"
  link: https://github.com/support-and-care/maven-support-and-care/issues/61

- type: DOCUMENTATION
  text: Write article "False statements about Maven: Maven is slow"
  link: https://github.com/support-and-care/maven-support-and-care/issues/263
