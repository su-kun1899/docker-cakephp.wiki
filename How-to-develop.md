## How to release

Create tag, and release to DockerHub automatically via GitHub Actions.

The name of the tag must follow the given format.

`{CakePHP semantic version}-php{php version}`

ex: [4.2.3-php8](https://github.com/su-kun1899/docker-cakephp/releases/tag/4.2.3-php8)

## Local testing

Before run tests locally, install [act](https://github.com/nektos/act).

```sh
act -j test -P ubuntu-18.04=nektos/act-environments-ubuntu:18.04
```
