# [2.0.0](https://github.com/GetResponse/oxlint-config/compare/v1.2.0...v2.0.0) (2026-12-23)

* feat(deps)!: require oxlint-tsgolint 7 ([dd11200](https://github.com/GetResponse/oxlint-config/commit/dd1120000bafc62181a4f1c0a3339e068aa9c83a))
* feat(rules)!: align rules with eslint-config ([99741d7](https://github.com/GetResponse/oxlint-config/commit/99741d7cb00189fc26f39683ed69392b22d6e1de))

### Bug Fixes

* **react:** drop crashing jsx-props-no-multi-spaces rule ([cf47197](https://github.com/GetResponse/oxlint-config/commit/cf47197dd22208feb8c80d02a448a3d518f82f79))

### BREAKING CHANGES

* oxlint ^1.75.0 and oxlint-tsgolint ^7.0.2001 are now required. Upgrade both together with this package.
* oxlint ^1.95.0 and oxlint-tsgolint ^7.0.2008 are now required. `@stylistic/list-style`, `func-name-matching`, `no-implied-eval`, `no-unreachable-loop`, `one-var`, `prefer-arrow-callback` and `prefer-regex-literals` are enabled and may report new problems. Run `oxlint --fix` for the fixable ones.

# [1.2.0](https://github.com/GetResponse/oxlint-config/compare/v1.1.1...v1.2.0) (2026-06-30)


### Features

* **deps:** update dependencies (oxlint, types, semver) to latest versions ([ef81bad](https://github.com/GetResponse/oxlint-config/commit/ef81bad65fcf5db39b104c10447722efb07cc497))

## [1.1.1](https://github.com/GetResponse/oxlint-config/compare/v1.1.0...v1.1.1) (2026-06-12)


### Bug Fixes

* **a11y:** adjust `aria-role` and `anchor-has-content` rules; correct typo in `ignoreNonDOM` ([67d08e9](https://github.com/GetResponse/oxlint-config/commit/67d08e985e6bdb5b234528ec43a7df2a6ce3e971))

# [1.1.0](https://github.com/GetResponse/oxlint-config/compare/v1.0.0...v1.1.0) (2026-06-12)


### Features

* **typescript:** replace deprecated `ban-types` with updated rules from typescript-eslint v8 ([fe69958](https://github.com/GetResponse/oxlint-config/commit/fe69958aa1b76329295f7e4e745ed8db56e21b42))

# 1.0.0 (2026-05-05)


### Features

* implement oxlint config with dynamic rule detection ([05c029b](https://github.com/GetResponse/oxlint-config/commit/05c029b6f05c4740c7fcea1fb925e8894abdc055))
