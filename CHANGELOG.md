# Changelog

All notable changes to [node-xsd-schema-validator](https://github.com/nikku/node-xsd-schema-validator) are documented here. We use [semantic versioning](http://semver.org/) for releases.

## Unreleased

___Note:__ Yet to be released changes appear here._

## 0.11.0

* `FEAT`: add `insecure` option to be able to parse huge schemata ([#44](https://github.com/nikku/node-xsd-schema-validator/issues/44))

## 0.10.0

* `CHORE`: simplify path resolution
* `CHORE`: log setup error with human readable message
* `CHORE`: require Node >= 18

## 0.9.0

* `FEAT`: add type definitions ([#36](https://github.com/nikku/node-xsd-schema-validator/issues/36), [#37](https://github.com/nikku/node-xsd-schema-validator/pull/37))

## 0.8.1

* `FIX`: ship `support` folder

## 0.8.0

* `FEAT`: change to Promise-based API, drop callbacks
* `CHORE`: require `node >= 16`
* `DEPS`: update to `which@4`

## 0.7.0

* `FEAT`: setup validation helper post install
* `FEAT`: add validator `#setup` hook
* `FEAT`: allow debug mode to be toggled via environment variable
* `FEAT`: gracefully handle missing `java`/`javac`

## ...

## 0.12.0

* `FIX`: keep validation messages longer than 8192 characters whole
* `FIX`: report a killed Java process as an invalid result

## ...


Check `git log` for earlier history.

