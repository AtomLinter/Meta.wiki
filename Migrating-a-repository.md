# Migrating to AtomLinter

To migrate an existing linter repository to the AtomLinter organization a few different methods can be followed.

## Transfer ownership on GitHub

This method will require giving ownership of your repository to one of the AtomLinter owners so they can transfer it over for you.

1. Go to Settings -> Danger Zone -> Transfer ownership
2. Transfer the ownership to the AtomLinter owner you are working with.
3. Wait for them to move the repository to the AtomLinter organization and add you as a Team maintainer to the team responsible for the repository, as well as explicit Admin rights (equivalent to Owner) to the repository.
4. Fix the repository path in `package.json` and anywhere else it is mentioned (`README.md`) and commit your changes.
5. Publish a new release.

## Clone and publish

This method has the advantage of not requiring transfer of ownership at any point, but that also means the disadvantage of this method is that any issues and pull requests currently on your repository are lost.

1. Have an organization owner create a repository of the same name on the organization and add you to it as an owner
2. If you don't already have a local clone of your repository, create one (`git clone https://github.com/package`)
3. Change to the repository folder
4. Fix the repository path in `package.json` and commit your changes (locally).
5. Add the AtomLinter repository as a remote. (`git remote add atomlinter https://github.com/AtomLinter/package`)
6. Push your commits to the new repository. (`git push atomlinter master`)
7. Checkout the new repository to a directory and change to it.
7. Publish a new version to apm. (`apm publish {major|minor|patch}`)

----

The first method is preferred as links to your old repository will automatically redirect to the new location, but either method should work.