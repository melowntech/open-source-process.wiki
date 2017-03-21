The Melown project openly welcomes contributions (bug reports, bug fixes, code
enhancements/features, etc.).  This document will outline some guidelines on
contributing to Melown.  As well, the Melown is a
great place to get an idea of how to connect and participate in the Melown community
and development.

Melown has the following modes of contribution:

- GitHub Commit Access (granted to long-term core developers)
- GitHub Pull Requests (accepted and moderated by contributors with git write access)

# Code of Conduct

Contributors to this project are expected to act respectfully towards others in
accordance with the [Melown Code of Conduct MISSING](MISSING LINK)

# Contributions and Licensing

Contributors are asked to confirm that they comply with the project [license](MISSING) guidelines.

## GitHub Commit Access

- proposals to provide developers with GitHub commit access shall be emailed to
  the [melown-devel mailing list]().  Proposals shall be approved by the Melown
  development team.  Committers shall be added by the project admin
- removal of commit access shall be handled in the same manner
- each committer must send an email to the Melown mailing list agreeing to the license guidelines (see
  [Contributions and Licensing Agreement Template]().  **This is only required once**
- each committer shall be listed in `COMMITTERS.txt`

## GitHub Pull Requests

- pull requests can provide agreement to license guidelines as text in the pull
  request or via email to the [Melown mailing list]()  (see [Contributions and
  Licensing Agreement Template]() ).  **This is only required
  for a contributor's first pull request.  Subsequent pull requests do not
  require this step**
- pull requests may include copyright in the source code header by the
  contributor if the contribution is significant or the contributor wants to
  claim copyright on their contribution
- all contributors shall be listed in [CONTRIBUTORS.txt]()
- unclaimed copyright, by default, is assigned to the main copyright holders as
  specified in [LICENSE.txt]()

## Contributions and Licensing Agreement Template

```
Hi all, I'd like to contribute <feature X|bugfix Y|docs|something else> to
PyWPS.  I confirm that my contributions to PyWPS will be compatible with the
PyWPS license guidelines at the time of contribution.
```


## GitHub

Code, tests, documentation, wiki and issue tracking are all managed on GitHub.
Make sure you have a [GitHub account](https://github.com/signup/free).

## Code Overview

- the Melown [wiki](Code-Architecture) documents an overview of the codebase [TODO]

## Documentation

[TODO]

## Bugs

The Melown `issue tracker <https://github.com/melown/PROJECT/issues>`_ is the
place to report bugs or request enhancements. To submit a bug be sure to specify
the Melown version you are using, the appropriate component, a description of how
to reproduce the bug, as well as the Python version and the platform.

## Forking Melown

Contributions are most easily managed via GitHub pull requests.  `Fork
<https://github.com/melown/PROJECT/fork>`_ Melown into your own GitHub
repository to be able to commit your work and submit pull requests.

## Development

### GitHub Commit Guidelines

- enhancements and bug fixes should be identified with a GitHub issue
- commits should be granular enough for other developers to understand the
  nature / implications of the change(s)
- for trivial commits that do not need `Travis CI
  <https://travis-ci.org/melown/PROJECT>`_ to run, include ``[ci skip]`` as
  part of the commit message
- non-trivial Git commits shall be associated with a GitHub issue.  As
  documentation can always be improved, tickets need not be opened for improving
  the docs
- Git commits shall include a description of changes
- Git commits shall include the GitHub issue number (i.e. ``#1234``) in the Git
  commit log message
- all enhancements or bug fixes must successfully pass all tests
  before they are committed

### Coding Guidelines

[TODO]

## Submitting a Pull Request

This section will guide you through steps of working on Melown.  This section
assumes you have forked Melown into your own GitHub repository. Note that 
`develop` is the main development branch in Melown; `master` is only used 
for stable releases and managed exclusively by the Melown core team.

```
  # clone the repository locally
  git clone git@github.com:USERNAME/melown.git
  cd melown
  
  TODO

  # add the main Melown development branch to keep up to date with upstream changes
  git remote add upstream https://github.com/melown/javascript.git
  git pull upstream develop

  # create a local branch off develop
  # The name of the branch should include the issue number if it exists
  git branch issue-72
  git checkout issue-72

   
  # make code/doc changes
  git commit -am 'fix xyz (#72)'
  git push origin issue-72

```

Your changes are now visible on your Melown repository on GitHub.  You are now
ready to create a pull request.  A member of the Melown team will review the pull
request and provide feedback / suggestions if required.  If changes are
required, make them against the same branch and push as per above (all changes
to the branch in the pull request apply).

The pull request will then be merged by the Melown team.  You can then delete
your local branch (on GitHub), and then update
your own repository to ensure your Melown repository is up to date with Melown
master:

```
  git checkout develop
  git pull upstream develop
```
