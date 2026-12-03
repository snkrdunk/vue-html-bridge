# @vue-html-bridge/adapter-markuplint

## 0.2.0

### Minor Changes

- b838a17: Require `markuplint` `^5.5.0` as a peer dependency to include the v5.5.0 config file resolution fix

## 0.1.0

### Minor Changes

- 9ce88e1: Initial implementation of the vue-html-bridge toolchain: variant generation
  and source mapping for Vue 3 SFC templates (`vue-html-bridge`), the
  validator adapter SPI and its contract testkit
  (`@vue-html-bridge/validator-api`, `@vue-html-bridge/adapter-testkit`), the
  analysis pipeline (`@vue-html-bridge/analyzer`), the built-in Markuplint
  adapter (`@vue-html-bridge/adapter-markuplint`), shared settings and
  external-adapter loading/trust gating (`@vue-html-bridge/settings`,
  `@vue-html-bridge/adapter-loader`), and both hosts
  (`@vue-html-bridge/language-server`, `@vue-html-bridge/cli`).

### Patch Changes

- Updated dependencies [9ce88e1]
  - @vue-html-bridge/validator-api@0.1.0
