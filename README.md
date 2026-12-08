# phpurs-starter

A minimal PureScript application compiled to **PHP 8.4+** with [`phpurs`](https://github.com/0x000000000000000000001/phpurs) (`prelude` + `effect` + `console` + Composer wiring). `src/Main.purs` prints `Hello, PHP from PureScript!`.

> **Want a zero-dependency project without Spago or Composer?** Run `phpurs init hello && cd hello && phpurs --main Main && php output/Main/main.mod.php`.

## Prerequisites

- **PHP 8.4+** (`php -v`; PHP 8.5 with Zend OPcache JIT gives the best throughput)
- **[`phpurs`](https://github.com/0x000000000000000000001/phpurs)** standalone native binary (embeds `mu` and `purescript-backend-optimizer` — **no `purs` fork required**):
  ```bash
  curl -fsSL https://raw.githubusercontent.com/0x000000000000000000001/phpurs/main/install.sh | sh
  ```
- **[Spago](https://github.com/purescript/spago)** (to fetch the PureScript packages listed in `spago.yaml` once into `.spago/`)
- **Composer** (optional — needed once you add PHP packages or `Aff`/Revolt)

## Build and run

```bash
spago fetch
phpurs --main Main --autoload-path vendor/autoload.php
php output/Main/main.mod.php
```

To emit a single self-contained PHP file instead of modular files:

```bash
phpurs --main Main --bundle-only --autoload-path vendor/autoload.php
php output/Main/main.bundle.php
```

### Optional npm workflow (no global install)

If you prefer keeping `phpurs` and `spago` local to `node_modules/`:

```bash
npm install
npm run fetch
npm run build
npm start
```

## Composer integration

When your project or `phpurs-*` dependencies require PHP packages (such as `revolt/event-loop`, `amphp/http-client`, or `amphp/postgres`), `phpurs` merges them into `output/composer.json` (`phpurs/lib-deps`). The root `composer.json` already references `output/` as a local path repository:

```bash
phpurs --main Main --autoload-path vendor/autoload.php
composer install
php output/Main/main.mod.php
```

When generated PHP requirements change, refresh them with:

```bash
composer update phpurs/lib-deps --with-dependencies
```

## Adding dependencies and FFI

- Pure PureScript packages come straight from the PureScript registry package set in `spago.yaml`.
- Libraries with JavaScript FFI (`prelude`, `effect`, `console`, `arrays`, `strings`, `aff`, …) use their `phpurs-*` port in `workspace.extraPackages`.
- For custom PHP FFI, place an ordinary PHP 8 file `<Module>.php` right beside `<Module>.purs` — see [Writing Idiomatic PHP FFI](https://github.com/0x000000000000000000001/phpurs/blob/main/docs/ffi-idiomatic.md) and the [Quickstart](https://github.com/0x000000000000000000001/phpurs/blob/main/docs/quickstart.md).

`output/`, `.spago/`, `node_modules/`, and `vendor/` are generated or installed directories.
