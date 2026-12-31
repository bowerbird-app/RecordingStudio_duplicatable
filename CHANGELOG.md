# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.0] - 2026-12-31

### Changed
- Development and dummy Gemfiles pin Recording Studio `v7.17.0` (`~> 7.17`), Accessible `v0.71.0` (`~> 0.71`), Trashable `v1.3.4` (`~> 1.3`), Metrics `v0.12.0` (`~> 0.12`), and FlatPack `v0.5.42` (`~> 0.5`). These are development and dummy pins. Runtime gemspec floors stay `recording_studio` `>= 7.0`, `< 8.0` and `recording_studio_accessible` `>= 0.44.0`, `< 1.0`. This gem's runtime dependencies are unchanged.
- Security: lockfile-only dependency updates (action_text-trix 2.1.21, bcrypt 3.1.22, bootsnap 1.27.1, brakeman 8.1.1, crass 1.0.10, devise 5.0.4, image_processing 2.3.4, kamal 2.13.0, msgpack 1.8.8, net-ssh 7.3.11, nokogiri 1.20.0, puma 8.2.1, rack 3.2.9, rdoc 8.2.0, simplecov 1.3.3, websocket-driver 0.9.2, websocket-extensions 0.3.0). Root and dummy `puma` exact pin `8.1.1` loosened to `~> 8.1`; dummy `image_processing` `~> 1.2` loosened to `~> 2.0` so the patched releases can resolve. `.ruby-version` and dummy `.ruby-version` are `3.3.14`.

### Upgrade notes
- Bump `recording_studio_duplicatable` to `1.3.0`. This gem has no migration.
- Hosts that copy the development pins should move to Recording Studio `v7.17.0`, Accessible `v0.71.0`, Trashable `v1.3.4`, Metrics `v0.12.0`, and FlatPack `v0.5.42`.
- Gemspec floors stay `recording_studio` `>= 7.0`, `< 8.0` and `recording_studio_accessible` `>= 0.44.0`, `< 1.0`.

## [1.2.0] - 2026-11-19

### Changed
- Development and dummy Gemfiles pin Recording Studio `v7.8.0` (`~> 7.8`), Accessible `v0.56.0` (`~> 0.56`), Trashable `v1.2.3` (`~> 1.2`), Metrics `v0.10.0` (`~> 0.10`), and FlatPack `v0.2.0` (`~> 0.2`).

### Upgrade notes
- Bump `recording_studio_duplicatable` to `1.2.0`. This gem has no migration.
- Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not.
- flat_pack 0.2.0 is supported; hosts moving to 0.2 must remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.
- Gemspec floors stay `recording_studio` `>= 7.0`, `< 8.0` and `recording_studio_accessible` `>= 0.44.0`, `< 1.0`. Hosts on FlatPack 0.1.x still resolve.

## [1.1.1] - 2026-11-18

### Changed
- Development and dummy Gemfiles pin Recording Studio `v7.7.1`, Accessible `v0.54.1`, Trashable `v1.2.1`, Metrics `v0.9.2`, and FlatPack `v0.1.378`.

### Upgrade notes
- Bump `recording_studio_duplicatable` to `1.1.1`. This gem has no migration.
- Hosts MUST run the Recording Studio 7.4, 7.5, and 7.7 migrations (`add_recording_studio_recordings_root_type_creation_index`, `enforce_recording_studio_recording_root_invariant`, and `replace_recording_studio_recordings_root_index`) before writing with Recording Studio 7.7. The dummy app does not copy those migrations.

## [1.1.0] - 2026-11-17

### Added
- `RecordingStudioDuplicatable.register_copy_rule(type, rule)` stores `:copy`, `:skip`, or a callable for a recordable type. Other gems register rules. This gem does not reference them.
- `copy_rules:` on `Duplicatable.to`, `duplicate_in_place!`, and `DuplicationService.call`. A per-call entry wins over the type option, which wins over the registry.
- Callables receive `source_recordable:`, `source_recording:`, `copy:`, and `context:` (`actor`, `root_recording`, `parent_recording`). They can change the copy before `save!`, or persist it themselves.
- Child class names `Access`, `AccessBoundary`, `AccessConstraint`, `AccessRequest`, `AccessRule`, and `Grant` are never copied. Class names ending in `Token` or `Secret` are never copied. A filter or a rule cannot turn those children on.

### Changed
- Version `1.0.0` to `1.1.0`.
- Each copied recordable still goes through Recording Studio `duplicate_recordable`, then the rename, then the copy rule, then `save!`.
- Copy rules also run for the recording you asked to duplicate. `:skip` on that top-level type is ignored. A callable on that type still runs.
- Children stay uncopied unless `include_children` or `exclude_children` is set. `:edit` is still required on the source, its parent, and each copied child.

### Upgrade notes
- Bump `recording_studio_duplicatable` to `1.1.0`. This gem has no migration.
- Register child copy behavior with `register_copy_rule` or pass `copy_rules:` on the duplication call. Do not teach this gem about another gem's recordables.
- Access grants, access requests, audience rules, tokens, and secrets are not copied as children. Copy those with their own write path when a product needs a new grant.

## [1.0.0] - 2026-11-15

### Removed
- `RecordingStudioDuplicatable::Hooks`.
- `RecordingStudioDuplicatable::Services::BaseService`.
- `RecordingStudioDuplicatable.configuration.hooks`.
- The `:hooks_registered` key on `RecordingStudioDuplicatable.configuration.to_h`.
- Engine lifecycle hooks `before_initialize`, `after_initialize`, and `on_configuration`.
- Engine model and controller extensions from `configuration.hooks`.
- The `recording_studio_duplicatable.prepare_capabilities` initializer. Registration still runs once from `recording_studio_duplicatable.apply_recording_studio_capabilities`. Reloads re-include capabilities through Recording Studio's `config.to_prepare`.

### Changed
- `DuplicationService` inherits `RecordingStudio::Services::BaseService`.
- `.call` still returns an object with `success?`, `failure?`, `value`, `error`, `errors`, `on_success`, `on_failure`, and `value!`. That object is `RecordingStudio::Services::BaseService::Result`.
- `DuplicationService` runs `before_service`, `after_service`, and `around_service` on `RecordingStudio.configuration.hooks`.
- `duplicate_in_place!` still runs `:after_duplicate` after the transaction. The hook is `RecordingStudio::Hooks`, so hosts register it with `RecordingStudio.configuration.hooks.on(:after_duplicate)`.
- The per-call `after_duplicate:` proc is unchanged.

### Upgrade notes
- Bump `recording_studio_duplicatable` to `1.0.0`. This gem has no migration.
- Delete references to `RecordingStudioDuplicatable::Hooks`, `RecordingStudioDuplicatable::Services::BaseService`, and `RecordingStudioDuplicatable.configuration.hooks`.
- Register `:after_duplicate` on `RecordingStudio.configuration.hooks`. A `before_service`, `after_service`, or `around_service` hook on that same registry now sees `DuplicationService`.
- Stop reading `:hooks_registered` from `RecordingStudioDuplicatable.configuration.to_h`.

## [0.8.0] - 2026-11-15

### Changed
- Version `0.7.0` to `0.8.0`
- Runtime dependency is `recording_studio` `>= 7.0`, `< 8.0` and `recording_studio_accessible` `>= 0.44.0`, `< 1.0`
- Development and dummy Gemfiles pin Recording Studio `v7.0.0`, Accessible `v0.44.0`, Trashable `v0.17.0`, and Metrics `v0.9.0`. FlatPack stays tag `v0.1.356`. `view_component` stays `4.19.0`
- Dummy seeds create the workspace root with `RecordingStudio.create_root_recording!`. A second seed leaves persisted recordables alone, because core 7 marks them readonly
- Dummy `authorize_write` allows any persisted user to create a root when `root_recording` is nil. Later writes still go through Accessible. The dummy does not set `allow_unauthorized_writes`
- The dummy app includes Recording Studio's `recording_studio_events.root_recording_id` migration

### Upgrade Notes
- Bump to `0.8.0`. No migration in this gem.
- Require Recording Studio `>= 7.0`, `< 8.0` and Accessible `>= 0.44.0`, `< 1.0`. Pin the tags above with `tag:`, not `branch: "main"` or a raw commit `ref:`
- `root_recording_for` only finds a root. Create one with `RecordingStudio.create_root_recording!(recordable, actor:)`
- Set `config.authorize_write` so a persisted user may create a root when `root_recording` is nil. Do not set `allow_unauthorized_writes`
- Run Recording Studio's `add_root_recording_id_to_recording_studio_events` migration before writing events
- Duplication behavior is unchanged

## [0.7.0] - 2026-11-06

### Changed
- Version `0.6.2` to `0.7.0`
- `RecordingStudioDuplicatable.authorized?` always calls `RecordingStudioAccessible.authorized?`. Hosts can no longer replace that check with `config.authorization_resolver`
- The built-in duplicate endpoint loads the target with `RecordingStudio::Recording.find_by` and requires Accessible `:view` before duplication. Trashed or otherwise unscoped rows are no longer found this way
- Dummy home lists and show pages only include recordings the current actor can `:view`
- Runtime Accessible dependency is `>= 0.15`. Development pins Recording Studio `v6.5.0`, Accessible `v0.24.2`, Trashable `v0.12.3`, and Metrics `v0.7.3`. Dummy `authorize_write` uses Accessible (`AccessCreationContext` for Access rows; otherwise `:edit` / `:admin`), not `actor.present?` or a self-grant

### Upgrade Notes
- Bump to `0.7.0`. No migration.
- Remove any `config.authorization_resolver` assignment. Grant `:edit` through Recording Studio Accessible instead of a custom resolver.
- Duplicate requests for recordings the actor cannot `:view` now flash the missing-recording message instead of an access-denied error. `:view` without `:edit` still fails duplication with the access-denied flash.
- Pin `recording_studio_accessible` to `v0.24.2` (or another `>= 0.15` release). Pin Recording Studio to `v6.5.0` in the host Gemfile. Set `config.authorize_write` through Accessible (`AccessCreationContext` for Access grants); do not use `actor.present?` or a self-grant.

## [0.6.2] - 2026-11-05

### Changed
- Version `0.6.1` to `0.6.2`
- Development and dummy lockfiles pin Rails `8.1.4.1`, rack `>= 3.2.8`, nokogiri `>= 1.19.5`, loofah `>= 2.25.3`, rails-html-sanitizer `>= 1.7.2`, and dummy net-ssh `>= 7.3.5`

### Upgrade Notes
- Bump to `0.6.2`. No migration. No behavior change.

## [0.6.1] - 2026-10-29

### Changed
- Version `0.6.0` to `0.6.1`
- Agent and Copilot project notes use `RecordingStudioDuplicatable` instead of leftover `GemTemplate` wording
- README documents the dummy and development Flatpack pin as git ref `1fcbafe94f8eb118f0a22182f63f5110fcc97a56` (`FlatPack::VERSION` `0.1.319`)

### Upgrade Notes
- Bump to `0.6.1`. No migration. No behavior change.

## [0.6.0] - 2026-10-27

### Changed
- Version `0.5.0` to `0.6.0`
- Runtime dependency is now `recording_studio` `>= 6.1.0` (tested with tag `v6.1.0`)
- Development and dummy apps pin `flat_pack` git ref `1fcbafe94f8eb118f0a22182f63f5110fcc97a56` (`FlatPack::VERSION` `0.1.319`) and `view_component` `4.19.0`
- `RecordingStudioDuplicatable::Configuration` stores `layout` through `RecordingStudio::Layout.accept`. The default is `nil`
- `RecordingStudioDuplicatable::ApplicationController` calls `recording_studio_layout` with that setting. `UsesDefaultLayout` and `layout "recording_studio/default_layout"` are gone
- The engine no longer ships `HomeController`, views, or `root "home#index"`. Its only route is `POST recordings/:recording_id/duplicate`. The overview page and `recording_studio.duplicatable.home.*` copy live in the dummy app at `/engine_status`
- Dummy pages set `content_for :title` and `content_for :subtitle`. The default layout renders the single page heading. Back links use `flat_pack_page_nav`. Page actions use `register_page_nav`
- Cards use `background`, `border`, and `shadow`. The removed `style:` keyword is gone from dummy views

### Upgrade Notes
- Move the host app to Recording Studio `v6.1.0` or newer (`tag: "v6.1.0"` when the gem comes from git). Stay on `0.5.x` if you are still on Recording Studio 4.
- Set `config.layout` only when this gem's screens should use a different layout than `RecordingStudio.configuration.layout`. Leave it `nil` to keep the shared default layout.
- Replace `recording_studio_page_nav` and inline page-level `FlatPack::PageTitle::Component` calls with `content_for :title`, `content_for :subtitle`, `flat_pack_page_nav`, and `register_page_nav`.
- Remove `style:` from `FlatPack::Card::Component`. Use `border:` and `shadow:` instead.
- Load Flatpack stylesheets before Tailwind.
- Sibling gems that still require `recording_studio` below 6 need a Bundler override such as `test/support/widen_recording_studio_requirement.rb` before `bundle install` can resolve `v6.1.0`.
- Duplication behavior is unchanged. Copy writes stay inside a transaction with row locks, and authorization still goes through `RecordingStudioAccessible.authorized?`.

## [0.5.0] - 2026-10-13

### Added
- English Rails I18n keys under `recording_studio.duplicatable.*` for the engine home page, duplication controller flashes, and the known access-denied error string shown in failure flashes
- Locale regression: every `lib/**/*.rb` file must not mention `i18n.load_path` / `I18n.load_path`
- Host override coverage: test-only fixture plus always-loaded boot-order guard on the rarely shown `flashes.no_recording` key
- Render-level literal-English asserts for the engine home page and duplication flashes

### Changed
- Version `0.4.1` → `0.5.0`
- Engine home copy and duplication controller notices/alerts resolve through `t(..., default: <main English>)` (English output unchanged)
- Known access-denied service errors stay English on the Result; the controller maps that English at flash render time so hosts can translate it

### Upgrade Notes
- Bump to `0.5.0`. No migration.
- English hosts need no change. Copy `recording_studio.duplicatable.*` keys into host locale files when translating.
- Hosts override by defining the same nested keys in their own `config/locales`.
- Generator CLI text, `ArgumentError`s, hook/log messages, `MissingDependencyError`, configuration defaults such as `" (Copy)"` (written into stored titles), and icon/style tokens stay untranslated.

## [0.4.1] - 2026-09-02

Cloud Agent Builds for this gem now match Billing 0.9.13. Boot files are
tracked. A warm snapshot skips provision and still fetches skills.

### Added
- `.cursor/fetch-skills.sh`, `.cursor/install.sh`, `.cursor/start.sh`, and
  `.cursor/environment.json` for Cloud Agent boot. Install skips apt,
  ruby-build, db:prepare, and tailwind when Ruby, bundle, and Postgres are
  already usable. A skippable provision failure does not fail the Build.
  Fetch-skills always runs last. Start only brings PostgreSQL up.

### Upgrade Notes
- No host or schema changes. Rebuild the Cloud Agent environment with Draft
  off so Build loads the pack.

## [0.4.0] - 2026-08-21

### Added
- Canonical host verb `include RecordingStudio::Capabilities::Duplicatable.to(**opts)` wrapping `RecordingStudio::Capabilities.include_for(:duplicatable, **options)`

### Changed
- Runtime dependency is now RecordingStudio `~> 4.2` (tested with `4.2.0`)
- Dummy recordables enable duplication with `.to` instead of `.with`
- Dummy app uses Recording Studio core default layout with Flatpack

### Upgrade Notes
- Host apps must move to RecordingStudio `~> 4.2` (`tag: "v4.2.0"` where a git tag is used). Stay on `0.3.x` if you are still on RecordingStudio 4.0/4.1.
- Enable duplication with `include RecordingStudio::Capabilities::Duplicatable.to(**opts)`. Installing the gem still does not enable the capability.
- Parent rules stay on `recording_studio_recordable`.
- Bare `include RecordingStudioDuplicatable::Capabilities::Duplicatable` and `.with(...)` remain aliases of `.to`.

## [0.3.0] - 2026-08-18

### Changed
- Runtime dependency is now RecordingStudio `~> 4.0` (tested with `4.0.0`)
- Runtime dependency is now Recording Studio Accessible `~> 0.6` (tested with the 0.6.0 RecordingStudio 4 support branch)
- Dummy app pins FlatPack `v0.1.129` and installs the RecordingStudio 4 harden / unique-root indexes
- Dummy app configures `RecordingStudioAccessible` `access_actor_types` so seed grants succeed under Accessible 0.5+

### Upgrade Notes
- Host apps must move to RecordingStudio `~> 4.0` and Recording Studio Accessible `~> 0.6` with this gem. Stay on `0.2.x` if you are still on RecordingStudio 3 / Accessible 0.3–0.5.
- Run `bin/rails generate recording_studio:migrations` and `bin/rails db:migrate` so the 4.0 harden / unique-root indexes are installed. Resolve duplicate root recordings before the unique index is created.
- Configure `config.access_actor_types` (for example `["User"]`) before granting access. Blank allowlists reject new grants since Accessible 0.5.0.
- Follow RecordingStudio 4.0 upgrade notes for implicit recording order (use `.recent` or explicit `order:`) and append-only events.
- Prefer `config.require_actor = true` (and optionally `authorize_write` / `max_metadata_bytes`) in production hosts.

## [0.2.0] - 2026-06-05

### Changed
- Focused the repository and documentation on the Recording Studio duplicatable addon
- Updated duplication to recursively copy descendant recordings when child copying is enabled
- Removed template-only example service and placeholder configuration settings
- Updated the addon for the RecordingStudio 3 API and recordable hierarchy declarations
- Switched runtime dependencies to RecordingStudio 3 and Recording Studio Accessible 0.3.x
- Documented host app setup for RecordingStudio 3, Recording Studio Accessible, and duplicatable capabilities

### Fixed
- Delegated duplication authorization through Recording Studio Accessible
- Preserved actor and impersonator resolution through Recording Studio configuration with Current fallbacks

## [0.1.0] - 2025-12-04

### Added
- Initial release
- Rails mountable engine structure
- PostgreSQL with UUID primary keys support
- TailwindCSS v4 integration
- GitHub Codespaces devcontainer configuration
- Docker Compose setup with PostgreSQL and Redis
- Install generator for host applications
- Comprehensive README and documentation
- Basic test suite with Minitest

[Unreleased]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.8.0...v1.0.0
[0.8.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.5.4...v0.6.0
[0.5.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/bowerbird-app/RecordingStudio_duplicatable/releases/tag/v0.1.0
