# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-31)

<section class="features">

### Features

-   [`2f63119`](https://github.com/stdlib-js/stdlib/commit/2f6311946a3be5d683c91f74553f3c473f8f77fb) - add float16 dtype support to `ndarray/find` [(#15867)](https://github.com/stdlib-js/stdlib/pull/15867)

</section>

<!-- /.features -->

<section class="commits">

### Commits

<details>

-   [`861adca`](https://github.com/stdlib-js/stdlib/commit/861adca398b8ce1b6e52b1c553d27f3168513c7f) - **docs:** use dedicated zero-dimensional tensor constructor in `ndarray/find` [(#18064)](https://github.com/stdlib-js/stdlib/pull/18064) _(by Philipp Burckhardt, Athan Reines)_
-   [`f3c58da`](https://github.com/stdlib-js/stdlib/commit/f3c58dac2e169f31ec9c66c28621bb972fd42805) - **docs:** fix incorrect outputs and broken examples [(#17827)](https://github.com/stdlib-js/stdlib/pull/17827) _(by Abhay Siri A M)_
-   [`b2c57cc`](https://github.com/stdlib-js/stdlib/commit/b2c57ccf2c715eb0d1711b4240e38e03957fb2c4) - **docs:** add missing comments [(#17244)](https://github.com/stdlib-js/stdlib/pull/17244) _(by Philipp Burckhardt)_
-   [`2f63119`](https://github.com/stdlib-js/stdlib/commit/2f6311946a3be5d683c91f74553f3c473f8f77fb) - **feat:** add float16 dtype support to `ndarray/find` [(#15867)](https://github.com/stdlib-js/stdlib/pull/15867) _(by Samarth Kolarkar)_
-   [`a0ddbae`](https://github.com/stdlib-js/stdlib/commit/a0ddbae6d3f4bb2b9f95ff2e249202a5d3c95e82) - **docs:** fix description and add missing spaces [(#14202)](https://github.com/stdlib-js/stdlib/pull/14202) _(by Philipp Burckhardt)_
-   [`cae5335`](https://github.com/stdlib-js/stdlib/commit/cae53357950b4c389b0020878c268995cd79d222) - **docs:** propagate develop fixes to sibling packages [(#12736)](https://github.com/stdlib-js/stdlib/pull/12736) _(by Philipp Burckhardt)_
-   [`6d6b9d4`](https://github.com/stdlib-js/stdlib/commit/6d6b9d42d8904ca49fb55e2ca464780573886aa0) - **bench:** refactor to use string interpolation in `@stdlib/ndarray` [(#11446)](https:-/github.com/stdlib-js/stdlib/pull/11446) _(by Karan Anand)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 5 people contributed to this release. Thank you to the following contributors:

-   Abhay Siri A M
-   Athan Reines
-   Karan Anand
-   Philipp Burckhardt
-   Samarth Kolarkar

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.1">

## 0.1.1 (2026-02-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2026-01-31)

<section class="features">

### Features

-   [`f8c51b3`](https://github.com/stdlib-js/stdlib/commit/f8c51b3a7653d158c23babe3b0986bb20b8b4029) - add `ndarray/find` [(#4398)](https://github.com/stdlib-js/stdlib/pull/4398)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`a0191a5`](https://github.com/stdlib-js/stdlib/commit/a0191a5c95f5f40d8247e1e5679812aef0d81b1c) - ensure sentinel value is passed through

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`b760fb5`](https://github.com/stdlib-js/stdlib/commit/b760fb5724fb36fb9ae5b18aaf642b3f25037cec): rename `sentinelValue` option to `sentinel`

    -   To migrate, users should update their usage of `sentinelValue` to use just `sentinel`.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`63e3c0c`](https://github.com/stdlib-js/stdlib/commit/63e3c0c70c31fae2111b4dfb4141a3665bc0dea0) - **test:** add tests to `ndarray/find` [(#9311)](https://github.com/stdlib-js/stdlib/pull/9311) _(by Muhammad Haris, Athan Reines, stdlib-bot)_
-   [`5149a6b`](https://github.com/stdlib-js/stdlib/commit/5149a6b650b60568bd0df248c2a97a3d8ca2ca87) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`90021da`](https://github.com/stdlib-js/stdlib/commit/90021dae5b5a3b4fbeb5e2366c71b5ddf2095555) - **chore:** clean-up _(by Athan Reines)_
-   [`daf2cc8`](https://github.com/stdlib-js/stdlib/commit/daf2cc847c77117f4c5ae4e5e99ae224bb592edc) - **refactor:** add writable parameter to `ndarray/base/spread-dimensions` [(#9370)](https://github.com/stdlib-js/stdlib/pull/9370) _(by Muhammad Haris, Athan Reines)_
-   [`b760fb5`](https://github.com/stdlib-js/stdlib/commit/b760fb5724fb36fb9ae5b18aaf642b3f25037cec) - **refactor:** rename `sentinelValue` option in `ndarray/find` _(by Muhammad Haris)_
-   [`a0191a5`](https://github.com/stdlib-js/stdlib/commit/a0191a5c95f5f40d8247e1e5679812aef0d81b1c) - **fix:** ensure sentinel value is passed through _(by Athan Reines)_
-   [`67f4feb`](https://github.com/stdlib-js/stdlib/commit/67f4feb3b59fc5466e8302977634d3d5113467a8) - **style:** remove space _(by Athan Reines)_
-   [`f8c51b3`](https://github.com/stdlib-js/stdlib/commit/f8c51b3a7653d158c23babe3b0986bb20b8b4029) - **feat:** add `ndarray/find` [(#4398)](https://github.com/stdlib-js/stdlib/pull/4398) _(by Gururaj Gurram, Athan Reines, stdlib-bot, Muhammad Haris)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 4 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Gururaj Gurram
-   Muhammad Haris
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

