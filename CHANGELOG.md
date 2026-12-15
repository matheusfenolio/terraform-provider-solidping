# Changelog

## [0.3.0](https://github.com/matheusfenolio/terraform-provider-solidping/compare/v0.2.0...v0.3.0) (2026-12-15)


### Features

* add show_subscriptions to solidping_status_page ([#24](https://github.com/matheusfenolio/terraform-provider-solidping/issues/24)) ([42541e8](https://github.com/matheusfenolio/terraform-provider-solidping/commit/42541e86a94d5b02c28a2a84adaa80bd824ebe83))
* check dependencies on solidping_check ([3182450](https://github.com/matheusfenolio/terraform-provider-solidping/commit/3182450b8a518dc9d3c0878f91162c093f710937))
* check dependencies on solidping_check ([#14](https://github.com/matheusfenolio/terraform-provider-solidping/issues/14)) ([3182450](https://github.com/matheusfenolio/terraform-provider-solidping/commit/3182450b8a518dc9d3c0878f91162c093f710937))
* check groups (solidping_check_group resource and data source) ([#13](https://github.com/matheusfenolio/terraform-provider-solidping/issues/13)) ([5ac3730](https://github.com/matheusfenolio/terraform-provider-solidping/commit/5ac37306b3fa6724f89ae215a4e2186a6b121fde))
* SolidPing provider with checks, channels, status pages and maintenance windows ([6cabda1](https://github.com/matheusfenolio/terraform-provider-solidping/commit/6cabda17fcb88c78037594644ab349b9c38c15c4))
* SolidPing provider with checks, channels, status pages and maintenance windows ([ee44b18](https://github.com/matheusfenolio/terraform-provider-solidping/commit/ee44b188ee54eb87e773c3a08d8b9682c0c87e1f))


### Bug Fixes

* **deps:** update module github.com/hashicorp/terraform-plugin-log to v0.11.0 ([#16](https://github.com/matheusfenolio/terraform-provider-solidping/issues/16)) ([9a38674](https://github.com/matheusfenolio/terraform-provider-solidping/commit/9a38674e8a56e8979228dcd186500654290c9667))
* don't report unknown-only list elements as duplicate status page resources ([#23](https://github.com/matheusfenolio/terraform-provider-solidping/issues/23)) ([50c0767](https://github.com/matheusfenolio/terraform-provider-solidping/commit/50c07676dfc504c7580d00eb1e65e641daa6b532))

## [0.2.0](https://github.com/fclairamb/terraform-provider-solidping/compare/v0.1.0...v0.2.0) (2026-12-01)


### Features

* check dependencies on solidping_check ([3182450](https://github.com/fclairamb/terraform-provider-solidping/commit/3182450b8a518dc9d3c0878f91162c093f710937))
* check dependencies on solidping_check ([#14](https://github.com/fclairamb/terraform-provider-solidping/issues/14)) ([3182450](https://github.com/fclairamb/terraform-provider-solidping/commit/3182450b8a518dc9d3c0878f91162c093f710937))


### Bug Fixes

* **deps:** update module github.com/hashicorp/terraform-plugin-log to v0.11.0 ([#16](https://github.com/fclairamb/terraform-provider-solidping/issues/16)) ([9a38674](https://github.com/fclairamb/terraform-provider-solidping/commit/9a38674e8a56e8979228dcd186500654290c9667))

## 0.1.0 (2026-11-22)


### Features

First release of the Terraform / OpenTofu provider for SolidPing.

* Provider configuration `endpoint` / `org` / `token`, with the `SOLIDPING_ENDPOINT`, `SOLIDPING_ORG` and `SOLIDPING_TOKEN` environment fallbacks
* Resources: `solidping_check`, `solidping_channel` (every type except Slack), `solidping_status_page`, `solidping_status_page_section`, `solidping_maintenance_window`
* Data sources: `solidping_check`, `solidping_channel`, `solidping_status_page`
* `terraform import` with `org/uid` on every resource
* Secrets in `config_sensitive` / `settings_sensitive`, stored encrypted by SolidPing and never read back
