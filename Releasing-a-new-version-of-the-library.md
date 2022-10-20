The process for releasing a new version of the library is as follows.

1. Create a new branch named `release-X.Y.Z`
2. Update the `VERSION` string in `setup.py`
3. Commit the changes and push the branch to GitHub
4. Merge the release branch into the main one
5. In GitHub, on the main page click 'create new release' and fill in the details:
  - create a new tag named `vX.Y.Z`
  - release name `Version X.Y.Z`
6. Creating the new release will trigger a Github action which builds a new Python wheel. Download the artifact and upload it using twine. We will automate this step in the near future.