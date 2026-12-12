[unreleased]

#### 2.9.1 / 2026-12-12
* security: treat a missing privacy flag as unknown (`null`) rather than public, matching Git Updater's fail-closed privacy gate
* security: stop adding the unscoped `gitea_server` host to every credential-host check; only registered repo hosts are authorized
* fix PHP 8.5 deprecation — cast the remote-install options key to string so a null repo no longer triggers the null-offset deprecation
* ci: add PHP 8.6 to the test matrix and a PHP 8.5/8.6 deprecation check (`bin/check-php-deprecations.sh`)

#### 2.9.0 / 2026-11-20
* read `tags` and `newest_tag` from the repo cache in `construct_download_link()` so non-fetch callers resolve the correct download endpoint even when the repo object has not been hydrated by a fetch (requires Git Updater 14.4+)
* fix `construct_download_link()` returning an empty download link when no release asset is found, failing the update instead of falling back to unbuilt tag source
* fix WPCS errors in the custom autoloader (missing @package tag, function docblock, short array syntax, array alignment, reserved $class param)
* fix repeated release-asset API calls in a fetch cycle — `parse_branch_response()` now seeds `type->branches` before resolving per-branch download links so `use_release_asset()`/`is_tag_target()` classify branch targets (not tags) during the loop; without the seeding every branch of a release-asset repo was treated as a tag and each `construct_download_link()` re-fetched the release assets (requires Git Updater 14.4+)
* security: contribute the configured Gitea server host through the new `gu_credential_hosts` filter so tokens are only sent to authorized hosts, and reject a `remote_install()` download link on an unauthorized host (requires Git Updater 14.4+)
* tests: run the PHPUnit suite under wp-env-macos — add phpunit + yoast/phpunit-polyfills dev deps, a coverage config, a `.wp-env.json` (PHP 8.2), a test bootstrap that loads the mounted main Git Updater plugin, and `test`/`test-ms`/`test-coverage`/`wp-env-start`/`wp-env-stop` composer scripts
* fix `tests/test-bootstrap.php` to call `set_credential_hosts()` with its full argument list
* ci: pin Composer `config.platform.php` to 8.0 (matching git-updater and the plugin's `Requires PHP: 8.0` header) and regenerate `composer.lock`, so the test suite installs on the same PHP 8.0–8.5 matrix as git-updater; add the PHP 8.0 `--ignore-platform-reqs` CI exception

#### 2.8.0 / 2026-07-24
* add custom autoloader

#### 2.7.0 / 2026-06-24
* show/hide settings fields based on OAuth setting
* add note about tokens stored in plaintext
* no longer using release asset redirect

#### 2.6.0 / 2026-05-31 🎂
* add release assets
* harden parsing of meta
* fix text-domain in `load_plugin_textdomain`
* move sort outside loop
* move download base outside of loop
* add `gu_dev_release_asset` filter
* use local variables

#### 2.5.0 / 2025-08-04
* add error checking to `parse_contents_response()`
* un-escape using `use`
* update `parse_tags()`

#### 2.4.4 / 2025-02-27
* add `added` meta data

#### 2.4.3 / 2025-02-21
* update workflow

#### 2.4.2 / 2025-01-05
* pass slug in credentials for authentication headers

#### 2.4.1 / 2025-01-02
* update `Gitea_API::parse_asset_dir_response`

#### 2.4.0 / 2024-12-30
* update for checking contents, assets, changes, and readmes

#### 2.3.3 / 2024-12-26
* revert fix for deprecated parameter

#### 2.3.2 / 2024-12-25
* update for no parameter in `get_remote_changes()`

#### 2.3.1 / 2024-12-23
* added code as Gitea API can get repo file/folder for more efficiency

#### 2.3.0 / 2024-12-23
* updates for new Git Updater features

#### 2.2.0 / 2024-12-11
* add/update GAs
* load in `init` for `_load_textdomain_just_in_time`

#### 2.1.0 / 2024-10-31 🎃
* update GitHub Actions
* don't save primary Gitea token during remote install

#### 2.0.2 / 2023-09-10
* WPCS 3.0.0

#### 2.0.1 / 2022-11-30
* add git icon to subtab
* update GA

#### 2.0.0 / 2022-04-24
* require PHP 7.2+

#### 1.2.0 / 2021-11-15
* use new filter to add repository types to Git Updater Additions

#### 1.1.1 / 2021-09-23
* switch from `PaND` to `WP_Dismiss_Notice`

#### 1.1.0 / 2021-07-05
* updated for PHP 5.6 compatibility, will remove when WP core changes minimum requirement

#### 1.0.1 / 2021-05-21
* removed old query arg authentication
* update readme
* add language pack updating

#### 1.0.0 / 2021-05-11
* update logo branding

#### 0.9.2 / 2021-04-25
* fix option name

#### 0.9.1 / 2021-04-12
* fix PHP error, filter must return value

#### 0.9.0 / 2021-04-11
* remove branch set from constructor

#### 0.8.1 / 2021-04-05
* update assets
* update hooks

#### 0.8.0 / 2021-03-18
* update namespacing
* requires Git Updater

#### 0.7.0 / 2021-03-15 🎂
* add filter `gu_post_api_response_body`
* add filter `gu_get_git_icon_data`
* add filter `gu_parse_enterprise_headers`
* more tests added

#### 0.6.0 / 2021-03-13
* remove constructor
* update `$auth_required`
* add some tests
* add filter `gu_get_repo_api`
* add filter `gu_get_auth_header`
* add filter `gu_post_get_credentials`
* add filter `gu_parse_release_asset`

#### 0.5.0 / 2021-03-12
* de-anonymize hooks
* add filters for language pack processing

#### 0.4.0 / 2021-03-10
* add data to `gu_api_repo_type_data`
* add filter `gu_install_remote_install` for remote install
* add filter `gu_api_url_type` for API URL data

#### 0.3.1 / 2021-03-08
* update namespace

#### 0.3.0 / 2021-03-07
* update for core plugin restructuring

#### 0.2.0 / 2021-03-07
* removed the API from GitHub Updater to it's own plugin
* updated i18n
