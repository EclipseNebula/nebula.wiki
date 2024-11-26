# Creating a new Nebula Release

This page describes how to create a new release.

Nebula uses the major.minor.service version semantics.

## New Minor Release Checklist

A minor release is a new release without an API break. The Minor Release versioning updates the second number, e.g., 2.7.0 -> 2.8.0.

### Steps to Create a New Minor Release:

#### Announce your plans on the mailing list
Announce your plan on the mailing list and describe that a new release is imminent. The project lead will be involved in some of the steps. The date of the release will be no later than 7 days after the announcement. 

[Message Template](mailto:nebula-dev@eclipse.org?subject=New%20Minor%20Release%202.X.0&body=Hi%20all%2C%0D%0A%0D%0AI%20want%20to%20create%20a%20new%20release%20version%202.X.0.%20The%20plan%20is%20to%20release%20no%20later%20than%207%20days%20after%20the%20date%20of%20this%20mail.%0D%0A%0D%0ABest%20regards%2C%0D%0A%0D%0AContri%20Butor%0D%0A%0D%0A%0D%0Ahttps%3A%2F%2Fgithub.com%2Feclipse%2Fnebula%2Ftree%2FV2.8.0)

#### Create a project in the project administration
The project lead defines the service release here https://projects.eclipse.org/projects/technology.nebula.

![600px-Nebpm](https://github.com/user-attachments/assets/f481463c-34b6-42c4-abc4-85260d04dbf9)


#### Minor Release
For a minor release, we must add a new milestone after or before a release is released. Milestones are the numbers of the next release.

[In Github](https://github.com/eclipse/nebula/milestones) press the "New Milestone" button:

![600px-Bugz1](https://github.com/user-attachments/assets/0492e98e-2b8f-496b-af30-21ba5b2fe5ab)


Enter the milestone information

![600px-Bugz2](https://github.com/user-attachments/assets/a0e2d036-17ca-408a-84ca-9d5f72455ba8)


#### Create a Release Bug
Create a release bug that you can use to commit your changes to the branch.

    Summary: Nebula x.x.x releng
    Milestone: x.x.x

[Press this link to create the bug](https://github.com/eclipse/nebula/issues/new)

#### Classify bugs
All the bugs that are going to be part of this release must have their milestones set in Github. All other bugs must move to the next milestone. 

![800px-Nebula_milestone](https://github.com/user-attachments/assets/914a9ce3-93b3-40c7-b612-40f389aaab73)


#### Update the Release Build configuration
There is a job that will push the latest snapshot to the release directory. The release directory has this form:

 [https://download.eclipse.org/nebula/releases/x.x.x/](https://download.eclipse.org/nebula/releases/2.4.2)

The [build configuration](https://ci.eclipse.org/nebula/job/nebula.release/configure) needs to contain your version number in the dropdown list.

![600px-Nebci1](https://github.com/user-attachments/assets/6f9eddeb-6d91-403a-86b7-1ddcd2bf7359)

Add your version number if it does not exist. Remove all the older version numbers to make sure these directories are never overwritten.

#### Update the Release Version Number
The release version number must be updated to the new version number. Don't forget the pom.xml and the version number in the update site.
For a Service Release

You have to push this version to the master branch first and then cherry-pick it in the release branch later.
For a Minor Release

You have to push this version to the master branch. This will trigger the build.

    releng/org.eclipse.nebula.updatesite/category.xml
    releng/org.eclipse.nebula.feature/feature.xml
    releng/org.eclipse.nebula.feature/pom.xml

![Nebupdvrs](https://github.com/user-attachments/assets/7b0b8527-cb70-4e54-8374-afc2a21f2206)

#### Promote the build candidate
Run [the release job](https://ci.eclipse.org/nebula/job/nebula.release). This will create the release directory from the latest build.

The build will be available here:

 [https://download.eclipse.org/nebula/releases/x.x.x/](https://download.eclipse.org/nebula/releases/2.4.2/)


##### Make sure to publish the correct build
You have to make sure that no other master build has executed in the meantime. The build is running if others make new PR against master or if someone pushes/merges to master. It is not likely that this will happen but in case it does:

You can add a comment to your PR ["retest this please"](https://plugins.jenkins.io/ghprb/) to trigger a new build from the PR.

![600px-Nebretest](https://github.com/user-attachments/assets/c13aa157-52c0-4c84-97b0-9ccf47c60cbe)

#### Announce the availability of the test release
Please let the list know that the release is ready for test: 

[Mail Template](mailto:nebula-dev@eclipse.org?subject=Service%20release%20X.X.X%20is%20ready%20for%20test&body=Hi%20all%2C%0D%0A%0D%0AThe%20release%20is%20available%20for%20download%20here%3A%0D%0A%0D%0Ahttps%3A%2F%2Fdownload.eclipse.org%2Fnebula%2Freleases%2Fx.x.x%2F%0D%0A%0D%0AAll%20interested%20parties%20and%20everyone%20that%20has%20added%20changes%20to%20this%20release%20please%20test.%0D%0A%0D%0ABest%20regards%2C%0D%0A%0D%0AContri%20Butor%0D%0A%0D%0A)

#### Update the website
If you have imported the psf file then you have the website checked out. The Nebula website is a separate project that uses Gerrit. You may add the PL and others as reviewers, or submit directly if you are confident. Every push to this website will be live within 5 minutes after submitting through Gerrit. Not much can break because we can always revert/resubmit.
What needs to be done

Basically you have to take care that [the downloads page is up to date](https://www.eclipse.org/nebula/downloads.php). This might involve creating and updating the Javadoc.

Just copy an existing release directory, make the obvious changes, edit the main downloads.php page, and you are done.

![Nebwebs1](https://github.com/user-attachments/assets/3d57332d-6c0b-4309-b20c-5fa83694b50f)


##### Updating the Javadoc
The Javadoc can be updated with the Javadoc Ant script. After the Javadoc has been generated, replace it in the release directory and push to Gerrit.

![500px-Newwebs2](https://github.com/user-attachments/assets/2ce8b41f-44f6-4e3d-8c2b-3030659ae563)

#### Add the Release to Github
After the release is live, it needs to be placed in GitHub:

https://github.com/eclipse/nebula/releases

Take a look at existing releases and duplicate this for the new release.

https://github.com/eclipse/nebula/releases/new

During this process, you can make a Tag of the working branch.

![600px-Nebrlsgh](https://github.com/user-attachments/assets/400b94db-bc5f-4bfd-b4f6-565486ca7258)

##### Remove Branch and Pull Request
After the release is created, you may delete the PR and the working branch. 

#### Close the Github Milestone
After the release is live, the GitHub milestone needs to be closed.

https://github.com/eclipse/nebula/milestones

Take a look at the existing milestones and duplicate this for the new milestone


![600px-Nebrlms](https://github.com/user-attachments/assets/9c25e4ea-0d5e-4a6c-8d68-0d2889aa51be)

##### Move all old issues
Issues that did not make the cut must be moved to the new milestone. 


#### Announce Success
You made it! Congratulations. Please announce the new release on the mailing list:

[Template Mail](mailto:nebula-dev@eclipse.org?subject=Service%20release%20X.X.X%20is%20released&body=Hi%20all%2C%0D%0A%0D%0AThe%20service%20release%20x.x.x%20is%20live.%0D%0A%0D%0Ahttps%3A%2F%2Fdownload.eclipse.org%2Fnebula%2Fdownloads.php%0D%0A%0D%0AThanks%20to%20everyone%20involved.%0D%0A%0D%0ABest%20regards%2C%0D%0A%0D%0AContri%20Butor%0D%0A%0D%0A)

#### Cleanup
Do not forget to close the pull request and delete the branch on GitHub.

## [[New Service Release Checklist|./Project Lead Resources/New Service Release Checklist]]

A Service Release is intended to fix a bug in the minor release. Service releases have the third number of the release set, e.g., 2.7.0 -> 2.7.1. To create a new Nebula Service Release, follow the steps below. To avoid unneeded risks, you must cherry-pick your changes on top of the latest released tag.

Before you start, open a new workspace and import this project set via Import/Team/Team Project Set.

### Steps to Create a New Service Release:

- [[Announce Service Release on Mailing List|./Project Lead Resources/Announce Service Release on Mailing List]]
- [[Create Service Release in Project Administration|./Project Lead Resources/Create Service Release in Project Administration]]
- [[Add GitHub Artifacts for Service Release|./Project Lead Resources/Add GitHub Artifacts for Service Release]]
- [[Create Release Bug|./Project Lead Resources/Create Release Bug]]
- [[Classify Bugs|./Project Lead Resources/Classify Bugs]]
- [[Update Version in Main Feature|./Project Lead Resources/Update Version in Main Feature]]
- [[Cherry-Pick Changes on Working Branch|./Project Lead Resources/Cherry-Pick Changes on Working Branch]]
- [[Create Pull Request in GitHub|./Project Lead Resources/Create Pull Request in GitHub]]
- [[Update Build Configuration|./Project Lead Resources/Update Build Configuration]]
- [[Promote Build Candidate|./Project Lead Resources/Promote Build Candidate]]
- [[Announce and Test Candidate|./Project Lead Resources/Announce and Test Candidate]]
- [[Update Website|./Project Lead Resources/Update Website]]
- [[Add Release to GitHub|./Project Lead Resources/Add Release to GitHub]]
- [[Close GitHub Milestone|./Project Lead Resources/Close GitHub Milestone]]
- [[Update NAN|./Project Lead Resources/Update NAN]]
- [[Announce Success|./Project Lead Resources/Announce Success]]
