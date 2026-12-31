---
title: "Kubernetes v1.39 Release Information"
weight: 98
slug: "release"
aliases: [ "/release" ]
description: |
  Information regarding the current release cycle including important dates,
  Release Team contact information, tracking spreadsheets and more!
---

# Kubernetes v1.39

#### Links

* [This document](https://git.k8s.io/sig-release/releases/release-1.39/README.md)
* [Release Team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.39/release-team.md)
* [Release Links](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.39/links.md)
* [v1.39 Release Calendar](https://rel.k8s.io/release-team-cal)
* [kubernetes/kubernetes v1.39 milestone](https://github.com/kubernetes/kubernetes/milestone/72)
* Contact: [#sig-release](https://kubernetes.slack.com/archives/C2C40FMNF) on
  slack, [release-team](mailto:release-team@kubernetes.io) on e-mail

#### Guides

* [Targeting Issues and PRs to This Milestone](https://git.k8s.io/community/contributors/devel/sig-release/release.md)
* [Triaging and Escalating Test Failures](https://git.k8s.io/community/contributors/devel/sig-testing/testing.md#troubleshooting-a-failure)

## Summary

The v1.39 release cycle is proposed as follows:

- **Monday 4th January 2027**: Week 1 - Release cycle begins
- **Wednesday 27th January 2027 (AoE) / Thursday 28th January 2027, 12:00 UTC**: Week 4 - [KEP Readiness Deadline][KEP Readiness Deadline]
- **Wednesday 3rd February 2027 (AoE) / Thursday 4th February 2027, 12:00 UTC**: Week 5 - [Enhancements Freeze][Enhancements Freeze]
- **Thursday 11th March 2027 (AoE) / Friday 12th March 2027, 12:00 UTC**: Week 10 - [Feature blog freeze][Feature blog freeze]
- **Monday 15th - Thursday 18th March 2027**: Week 11 - KubeCon EU
- **Tuesday 23rd March 2027 (AoE) / Wednesday 24th March 2027, 12:00 UTC**: Week 12 - [Code Freeze][Code Freeze] and [Test Freeze][Test Freeze]
- **Wednesday 14th April 2027 (AoE) / Thursday 15th April 2027, 12:00 UTC**: Week 15 - [Docs Freeze][Docs Freeze]
- **Wednesday 28th April 2027**: Week 17 - Kubernetes v1.39.0 released

> [!NOTE]
> Deadlines are expressed in "Anywhere on Earth" (AoE) time. This means the date ends when the calendar day finishes in the last timezone on Earth (UTC-12).
> Example: A deadline of Thursday, Oct 16 (AoE) gives contributors their full Thursday everywhere in the world. The cutoff therefore would be Friday, Oct 17 at 12:00 UTC.

## Timeline

| **What**                                                             | **Who**                       | **When**                                                                 | **Week** | **Release Signal**                                                       |
|----------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------------|----------|--------------------------------------------------------------------------|
| Start of Release Cycle                                               | Lead                          | Monday 4th January 2027                                                  | week 1   | [master-blocking], [master-informing]                                    |
| Start Enhancements Tracking                                          | Enhancements Lead             | Monday 4th January 2027                                                  | week 1   |                                                                          |
| Schedule finalized                                                   | Lead                          | Friday 8th January 2027                                                  | week 1   |                                                                          |
| Team finalized                                                       | Lead                          | Friday 8th January 2027                                                  | week 1   |                                                                          |
| Begin APAC-friendly meetings                                         | ALL                           | Wednesday 13th January 2027                                              | week 2   |                                                                          |
| Call for KEP Readiness Deadline and Enhancements Freeze [Exceptions] | Lead                          | Thursday 21st January 2027                                               | week 3   |                                                                          |
| **Begin enforcing [KEP Readiness Deadline]**                         | Enhancements Lead             | Wednesday 27th January 2027 (AoE) / Thursday 28th January 2027 12:00 UTC | week 4   |                                                                          |
| v1.39.0-alpha.1 released                                             | Branch Manager                | Wednesday 27th January 2027                                              | week 4   |                                                                          |
| Start Release Notes Draft                                            | Docs Lead                     | Wednesday 27th January 2027                                              | week 4   |                                                                          |
| **Begin [Enhancements Freeze]**                                      | Enhancements Lead             | Wednesday 3rd February 2027 (AoE) / Thursday 4th February 2027 12:00 UTC | week 5   |                                                                          |
| v1.39.0-alpha.2 released                                             | Branch Manager                | Wednesday 10th February 2027                                             | week 6   |                                                                          |
| v1.39.0-alpha.3 released                                             | Branch Manager                | Wednesday 24th February 2027                                             | week 8   |                                                                          |
| Brace Yourself, Code Freeze is Coming                                | Comms / Release Signal        | Monday 1st March 2027                                                    | week 9   |                                                                          |
| Docs deadline - Open placeholder PRs                                 | Docs Lead                     | Thursday 4th March 2027 (AoE) / Friday 5th March 2027 12:00 UTC          | week 9   |                                                                          |
| v1.39.0-beta.0 released                                              | Branch Manager                | Wednesday 10th March 2027                                                | week 10  |                                                                          |
| Begin [Feature blog freeze] - Open placeholder PRs                   | Comms Lead                    | Thursday 11th March 2027 (AoE) / Friday 12th March 2027 12:00 UTC        | week 10  |                                                                          |
| Call for Code Freeze [Exceptions]                                    | Lead                          | Friday 12th March 2027                                                   | week 10  |                                                                          |
| KubeCon EU                                                           |                               | Monday 15th - Thursday 18th March 2027                                   | week 11  |                                                                          |
| **Begin [Code Freeze] and [Test Freeze]**                            | Branch Manager                | Tuesday 23rd March 2027 (AoE) / Wednesday 24th March 2027 12:00 UTC      | week 12  |                                                                          |
| Deprecations and Removals blog (mid-cycle blog) published            | Comms Lead                    | Tuesday 30th March 2027                                                  | week 13  |                                                                          |
| **Begin [Burndown]** (Meetings on Mon / Wed / Fri)                   | ALL                           | Wednesday 31st March 2027                                                | week 13  |                                                                          |
| Docs deadline - PRs ready for review                                 | Docs Lead                     | Tuesday 6th April 2027                                                   | week 14  |                                                                          |
| Release Highlights deadline                                          | Comms Lead                    | Tuesday 6th April 2027                                                   | week 14  |                                                                          |
| Feature blogs ready to review                                        | Enhancement Owner / SIG Leads | Monday 12th April 2027                                                   | week 15  |                                                                          |
| **Burndown Meetings daily (Tue & Thu over Slack)**                   | ALL                           | Monday 12th April 2027                                                   | week 15  |                                                                          |
| release-1.39 branch created                                          | Branch Manager                | Wednesday 14th April 2027                                                | week 15  |                                                                          |
| release-1.39 jobs created                                            | Branch Manager                | Wednesday 14th April 2027                                                | week 15  |                                                                          |
| v1.39.0-rc.0 released                                                | Branch Manager                | Wednesday 14th April 2027                                                | week 15  | [1.39-informing], [1.39-blocking], [master-blocking], [master-informing] |
| Start final draft of Release Notes                                   | Docs Lead                     | Wednesday 14th April 2027                                                | week 15  |                                                                          |
| **[Docs Freeze]**                                                    | Docs Lead                     | Wednesday 14th April 2027 (AoE) / Thursday 15th April 2027 12:00 UTC     | week 15  |                                                                          |
| v1.39.0-rc.1 released                                                | Branch Manager                | Wednesday 21st April 2027                                                | week 16  |                                                                          |
| Release blog ready to review                                         | Comms / Docs                  | Thursday 22nd April 2027 (AoE) / Friday 23rd April 2027 12:00 UTC        | week 16  |                                                                          |
| Final Release Notes complete / PR Merged                             | Docs Lead                     | Monday 26th April 2027 (AoE) / Tuesday 27th April 2027 12:00 UTC         | week 17  |                                                                          |
| **v1.39.0 released**                                                 | Branch Manager                | Wednesday 28th April 2027                                                | week 17  |                                                                          |
| Release blog published                                               | Comms Lead                    | Wednesday 28th April 2027                                                | week 17  |                                                                          |
| [Thaw]                                                               | Branch Manager                | Wednesday 28th April 2027                                                | week 17  |                                                                          |
| Feature blog publication starts                                      | Comms Lead                    | Thursday 29th April 2027                                                 | week 17  |                                                                          |

## Phases

Please refer to the [release phases document](../release_phases.md).

[KEP Readiness Deadline]: ../release_phases.md#kep-readiness-deadline

[Enhancements Freeze]: ../release_phases.md#enhancements-freeze

[Burndown]: ../release_phases.md#burndown

[Code Freeze]: ../release_phases.md#code-freeze

[Exceptions]: ../release_phases.md#exceptions

[Thaw]: ../release_phases.md#thaw

[Test Freeze]: ../release_phases.md#test-freeze

[Docs Freeze]: ../release_phases.md#docs-freeze

[Feature blog freeze]: ../release_phases.md#feature-blog-freeze

[master-blocking]: https://testgrid.k8s.io/sig-release-master-blocking#Summary

[master-informing]: https://testgrid.k8s.io/sig-release-master-informing#Summary

[1.39-blocking]: https://testgrid.k8s.io/sig-release-1.39-blocking#Summary

[1.39-informing]: https://testgrid.k8s.io/sig-release-1.39-informing#Summary
