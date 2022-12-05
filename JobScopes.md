# Job visibility

## Dev notes

Although scopes are useful for controlling which jobs show up in `Get-Stencil` etc., it should never cause the user
to **have to** define a scope.  In most simple cases, each "project type" is going to be a single stencil file with
one or two jobs an lots of steps.  It is not the common case to have many small stencils.

Given that, if a user creates a `stencil.yml` file with one or two jobs, they probably want them all to show up.
That means the default scope is whatever makes them show in `Get-Stencil`

Another way to say that is:

Users "hide jobs" using downlevel scopes rather than "expose jobs" using uplevel scopes.

## Why ?

In `Stencil`, a job is a reusable component, while a step is not.  Because of this, one way of organizing jobs is to
break down a job into separate smaller jobs, where those can be used in other jobs.  For example:

```yaml
jobs:
  git_repo_config:
   name: Configuration files for local git repository
   steps:
    - git_ignore:
    - git_attributes:
    - git_version:
  git_ignore:
    name: Add the .gitignore file to the project
    steps:
      - copy:
          Path: ${SourceDir}/gitignore
          Destination: ${CurrentDir}/.gitignore
  git_attributes:
    name: Add the .gitattributes file to the project
    steps:
      - copy:
          Path: ${SourceDir}/gitattributes
          Destination: ${CurrentDir}/.gitattributes
  git_version:
    name: Add the GitVersion.yml file to the project
    steps:
      - copy:
          Path: ${SourceDir}/GitVersion.yml
          Destination: ${CurrentDir}/GitVersion.yml
```

This is a great way to make a lot of small, composable jobs that can be combined in different ways in support of
multiple larger jobs.  However, when *running* stencil, the larger jobs are the ones that will usually be run.  To
help with keeping the list managable, stencil supports `job scopes` which define their visibility.

## Scopes

- **global**

  This is the highest scope.  Any function, job or operation has visibility of this job.  These are the jobs listed
  by `Get-Stencil` by default.

  If a stencil contains only one job, then by default, it's scope will be `global`.

- **shared**

- **stencil**

  This is the "file" scope.  All jobs defined in the same `stencil.yml` will have access to these jobs, but will not
  be seen outside the file.

  This is the default visibility, if no `scope:` key is present, the job will have
  `scope: stencil`.  Note that if all of the jobs in a stencil
