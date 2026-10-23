# phpurs-starter

A minimal PureScript application compiled to PHP. `src/Main.purs` prints
`Hello, PHP from PureScript!`.

## Requirements

Use Node.js/npm, PHP 8.4 or newer, and Composer. Before building, prepare a
PHPurs launcher and the custom PureScript compiler that produces typed CoreFn;
see the [compiler setup instructions](https://github.com/0x000000000000000000001/phpurs#build-the-backend). Both `phpurs` and that fork's
`purs` executable must be available to Spago. The standard PureScript compiler is
not interchangeable with this fork.

`package.json` declares the npm PHPurs package, the custom compiler's Git package,
and Spago. Installing those dependencies may run their own installation/build
scripts; this template does not bootstrap the compiler workspace. For a prepared
local toolchain, put its launcher directories on `PATH` and set
`workspace.backend.cmd` to the local PHPurs launcher if necessary. Verify which
`purs` Spago selects, including executables installed in `node_modules/.bin`.

## Install, build, and run

Run these commands from this directory:

```sh
npm install
npm run build
composer install
npm start
```

Build before installing Composer dependencies: PHPurs generates
`output/composer.json`, which the root `composer.json` uses as the local
`phpurs/lib-deps` package. On the first install, Composer creates a lockfile;
subsequent installs use it. When the generated PHP requirements change, resolve
that change explicitly with `composer update phpurs/lib-deps --with-dependencies`.

`npm start` only runs `output/Main/main.mod.php`. That generated entrypoint loads
`vendor/autoload.php` when present. Rebuild with `npm run build` after changing
PureScript source. Commit `package-lock.json`, `spago.lock`, and `composer.lock`
in applications created from this template to retain resolved dependency versions.

## Adding dependencies

`spago.yaml` includes the three PHP FFI overrides used by this example:
`prelude`, `effect`, and `console`. Add overrides for further dependencies that
need PHP foreign implementations; packages written entirely in PureScript can
come from the registry package set. Keep build flags in `workspace.backend.args`
and application PHP requirements in the root `composer.json`.

`output/`, `.spago/`, `node_modules/`, and `vendor/` are generated or installed
files. Edit `src/` and the root configuration files instead.
