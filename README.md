eslint-docker
=============

> [!WARNING]
> This project is archived and no longer maintained.
> Consider using [Oxlint](https://github.com/oxc-project/oxc) instead, which is significantly faster and supports most of the ESLint core rules.
> Standalone binaries are available from [its releases](https://github.com/oxc-project/oxc/releases).

[ESLint](https://github.com/eslint/eslint) Docker Image with [@eslint/js](https://github.com/eslint/eslint/tree/main/packages/js)

How to Use
----------

```console
docker container run --rm -u "$(id -u):$(id -g)" -v "$PWD":/work:ro ghcr.io/shakiyam/eslint .
```

`@eslint/js` is installed in the image and resolvable from your `eslint.config.js`:

```js
const js = require('@eslint/js');

module.exports = [
  js.configs.recommended
];
```

Author
------

[Shinichi Akiyama](https://github.com/shakiyam)

License
-------

[MIT License](https://opensource.org/licenses/MIT)

The MIT License applies only to the files in this repository. The image also contains other software under its own licenses.
