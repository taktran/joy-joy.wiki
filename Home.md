## Publishing

To publish a new package to npm:

* [Draft a new release](https://github.com/taktran/joy-joy/releases/new)
* CircleCI will automatically publish to [joy-joy](https://www.npmjs.com/package/joy-joy) on npm

### Setup

To set up CircleCI for publishing (NOTE: don't need to do this again):

* Create a new npm auth token, and add it to the `NPM_AUTH_TOKEN` [CircleCI environment vars](https://circleci.com/gh/taktran/joy-joy/edit#env-vars)
* Provision a GitHub deploy key
  * Generate a new key on your local machine: `ssh-keygen -m PEM -t rsa -C "ci-build@tutaktran.com"`
  * Add the _private_ key to [CircleCI ssh page](https://circleci.com/gh/taktran/joy-joy/edit#ssh) with hostname `github.com`, and delete the private key
  * Get the `Fingerprint` generated and put it into the `.circleci/config.yml` build step where required:

        - add_ssh_keys:
            fingerprints:
              - "<fingerprint>"

  * Make sure "Pass secrets to builds from forked pull requests" is set to its default of "Off" in [Advanced settings](https://circleci.com/gh/taktran/joy-joy/edit#advanced-settings)
  * Upload the _public_ key to [GitHub deploy keys](https://github.com/taktran/joy-joy/settings/keys), making sure to "Allow write access"



