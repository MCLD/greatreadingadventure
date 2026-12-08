# GRA Developer Documentation - Release engineering

## Overview

Currently release packages are built using our workflow action CI process. This process relies on [MCLD/buildscript](https://github.com/MCLD/buildscript) for build and release logic.

## Creating a release

### Baseline tasks

1. Ensure the project builds.
2. Ensure all tests pass.
3. Ensure there are no outdated packages (or if there are, that there's a reason why they aren't being updated).
4. Ensure any new images are optimized (e.g. `ImageOptim`, `pngcrush`, `guetzli`, `svgo`, etc.).

### Create the branch

Create a branch of the project named `release/x.y.z` (include `z` even if it is 0). **Do not push this into the main GRA repository**. Only push this to your fork. If you are worried you will forget this step, perform these actions in a separate local folder that doesn't have the `MCLD/greatreadingadventure` remote configured (i.e. clone into another folder based off your fork, make all these changes, and then at the final step add the `MCLD/greatreadingadventure` remote and push to it).

### Update documentation

Areas to check:

- `README.md` - front matter
- `CREDITS.md` - For added/removed items
- `dev/` - Developer documentation
- `docs/` - Web site, specifically `index.md` and a new post in `_posts/`
- `manual/` - Software manual, specifically `conf.py`
- Search all files in project for the prior GRA version and update
- If there's been a framework upgrade, search all files in the project for the old framework version

### Check avatar project is up to date

If there have been changes to the avatars, take these steps:

1. Ensure the [MCLD/gra-avatars](https://codeberg.org/MCLD/gra-avatars) project is up-to-date and has a successfully built release .ZIP file. There's no build process here - the release will produce a .ZIP file of the repository.
2. Test the .ZIP file produced by the release (unzip the contents locally into `src/GRA.Web/assets/` in a folder named named `defaultavatars`. The avatar file will not upload by default through the Web interface due to its size).
3. In the GRA project, update `release-prep.bash` to reference the new avatar release file.

When the project's action runs against a git branch named in the format `release/x.y.z`, it will download and incorporate the avatars into the Docker image and final package.

### Update project versions

1. Update the `<Version>` tag in each `.csproj` file in the project.
2. Also update the `<FileVersion>` tag in the `GRA.Web.csproj` file.

### Changelog

1. Add a header under `Unreleased` with the version number and release date.
2. Add a link at the bottom of the file to go to the expected release URL for that release.

### Release notes

1. Create a release notes file in `re/x.y/Release Notes x.y.z.md`. Use existing release notes as a template.
2. Update or create the `re/x.y/docker-hub-readme.md` file.

### Test building the release

1. Enable Actions for your fork of the repository
2. To test uploads to Docker Hub:
   1. Generate a [Personal Access Token](https://docs.docker.com/docker-hub/access-tokens/).
   2. Add a repository secret called `CR_USER` containing your Docker ID (for authentication).
   3. Add a repository secret called `CR_OWNER` containing your Docker ID (for the repository to upload to).
   4. Add a repository secret called `CR_PASSWORD` containing your PAT generated above.
3. Push your local `release/x.y.z` branch to **your fork** of the `greatreadingadventure` project.
4. Monitor the Actions tab to see if the build is successful.

If everything worked, you should see:

- An uploaded Docker image to Docker Hub (if configured).
- A .ZIP file attached to the "Build - action" workflow.

### Test the release

1. Test the Docker image in a Linux Docker container environment and ensure it works properly.
2. Test the .ZIP attached to the "Build - action" workflow (ideally in a Windows environment) and ensure it works properly.

### Execute the release

1. Push your `release/x.y.z` branch to the [MCLD/greatreadingadventure](https://codeberg.org/MCLD/greatreadingadventure) repository.
2. Once the build is complete, verify Docker images were pushed to the [Docker Hub](https://hub.docker.com/r/mcld/gra/tags?page=1&ordering=last_updated) correctly.
3. Download the .ZIP file attached to the "Build - action" workflow. Unzip that, inside you should find a single file: `GreatReadingAdventure-vx.y.z.zip`.
4. Open a pull request to merge the `release/x.y.z` branch into `main`.
5. Perform the merge once the actions all clear.
6. [Draft a new release](https://codeberg.org/MCLD/greatreadingadventure/releases/new)
   1. Push the tag (e.g. `git push codeberg tag vx.y.z`)
   2. In the "Tag name" field, enter `vx.y.z` and ensure it's listed as an existing tag.
   3. In the "Release title" field, enter "Great Reading Adventure vx.y.z".
   4. Paste the release notes into the "Describe this release" field.
   5. Upload the `GreatReadingAdventure-vx.y.z.zip` to your release. Ensure it uploads successfully.
   6. Publish the release.
7. Update the [Docker Hub readme](https://hub.docker.com/r/mcld/gra) if necessary.
