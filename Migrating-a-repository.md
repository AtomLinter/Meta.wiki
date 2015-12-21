# Migrating to AtomLinter

To migrate an existing linter repository to the AtomLinter organization a few different methods can be followed.

## Clone and publish

The simplest method is the following:

1. Have an organization owner create a repository of the same name on the organization and add you to it as an owner
2. "Just clone your remote, add that as remote, push to it"
3. Fix the repository path in `package.json`
4. Publish a new version (`apm publish {major|minor|patch}`)

This method has the advantage of not requiring transfer of ownership at any point, but that also means the disadvantage of this method is that any issues and pull requests currently on your repository are lost. If this is a problem then the next method will need to be followed.

## Transfer ownership on GitHub

This method will require giving ownership of your repository to one of the AtomLinter owners so they can transfer it over for you.

1. Go to Settings -> Danger Zone -> Transfer ownership
2. Transfer the ownership to the AtomLinter owner you are working with.
3. Wait for them to move the repository to the AtomLinter organization and add you as an owner to the team responsible for the repository.