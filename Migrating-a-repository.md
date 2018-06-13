# Migrating to AtomLinter

To migrate an existing linter repository to the AtomLinter organization a few different methods can be followed.

## Transfer ownership on GitHub

This method is very much preferred, as any attempt to access the old location will automatically be redirected to the new spot.

1. Have a organization owner add you as a member of the organization.
2. Go to Settings -> Danger Zone -> Transfer ownership
3. Transfer the ownership of the repository to the `AtomLinter` organization.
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