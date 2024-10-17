# Creating a new Nebula Release

This page describes how to create a new release.

Nebula uses the major.minor.service version semantics.

## [[Project Lead resources/New Minor Release Checklist|New Minor Release Checklist]]

A minor release is a new release without an API break. The Minor Release versioning updates the second number, e.g., 2.7.0 -> 2.8.0.

### Steps to Create a New Minor Release:

- [[Project Lead resources/Announce the Release on Mailing List|Announce the Release on Mailing List]]
- [[Project Lead resources/Create Service Release in Project Administration|Create Service Release in Project Administration]]
- [[Project Lead resources/Add GitHub Artifacts for Minor Release|Add GitHub Artifacts for Minor Release]]
- [[Project Lead resources/Create Release Bug|Create Release Bug]]
- [[Project Lead resources/Classify Bugs|Classify Bugs]]
- [[Project Lead resources/Update Build Configuration|Update Build Configuration]]
- [[Project Lead resources/Update Version in Main Feature|Update Version in Main Feature]]
- [[Project Lead resources/Promote Build Candidate|Promote Build Candidate]]
- [[Project Lead resources/Announce and Test Candidate|Announce and Test Candidate]]
- [[Project Lead resources/Update Website|Update Website]]
- [[Project Lead resources/Add Release to GitHub|Add Release to GitHub]]
- [[Project Lead resources/Close GitHub Milestone|Close GitHub Milestone]]
- [[Project Lead resources/Update NAN|Update NAN]]
- [[Project Lead resources/Announce Success|Announce Success]]

## [[Project Lead resources/New Service Release Checklist|New Service Release Checklist]]

A Service Release is intended to fix a bug in the minor release. Service releases have the third number of the release set, e.g., 2.7.0 -> 2.7.1. To create a new Nebula Service Release, follow the steps below. To avoid unneeded risks, you must cherry-pick your changes on top of the latest released tag.

Before you start, open a new workspace and import this project set via Import/Team/Team Project Set.

### Steps to Create a New Service Release:

- [[Project Lead resources/Announce Service Release on Mailing List|Announce Service Release on Mailing List]]
- [[Project Lead resources/Create Service Release in Project Administration|Create Service Release in Project Administration]]
- [[Project Lead resources/Add GitHub Artifacts for Service Release|Add GitHub Artifacts for Service Release]]
- [[Project Lead resources/Create Release Bug|Create Release Bug]]
- [[Project Lead resources/Classify Bugs|Classify Bugs]]
- [[Project Lead resources/Update Version in Main Feature|Update Version in Main Feature]]
- [[Project Lead resources/Cherry-Pick Changes on Working Branch|Cherry-Pick Changes on Working Branch]]
- [[Project Lead resources/Create Pull Request in GitHub|Create Pull Request in GitHub]]
- [[Project Lead resources/Update Build Configuration|Update Build Configuration]]
- [[Project Lead resources/Promote Build Candidate|Promote Build Candidate]]
- [[Project Lead resources/Announce and Test Candidate|Announce and Test Candidate]]
- [[Project Lead resources/Update Website|Update Website]]
- [[Project Lead resources/Add Release to GitHub|Add Release to GitHub]]
- [[Project Lead resources/Close GitHub Milestone|Close GitHub Milestone]]
- [[Project Lead resources/Update NAN|Update NAN]]
- [[Project Lead resources/Announce Success|Announce Success]]
