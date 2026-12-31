# RecordingStudio Duplicatable

`RecordingStudio Duplicatable` is a Rails engine addon that adds a simple, opt-in duplication capability to Recording Studio recordables.

## What it does

- Registers a `:duplicatable` capability with Recording Studio
- Lets recordable models opt in explicitly
- Duplicates a recording in place under the same parent
- Renames the duplicate with configurable prefix/suffix rules
- Recursively duplicates descendant recordings when child copying is enabled
- Uses Recording Studio Accessible for duplication authorization while preserving parent/root recording relationships
- Ships with a built-in duplication controller and route for simple buttons/links
- Exposes a small controller-friendly `DuplicationService`

## Installation

Add Recording Studio core, Recording Studio Accessible, and this addon to your host app:

```ruby
gem "recording_studio", "~> 7.17", github: "bowerbird-app/RecordingStudio", tag: "v7.17.0"
gem "flat_pack", "~> 0.5", github: "bowerbird-app/flatpack", tag: "v0.5.42"
gem "recording_studio_accessible", "~> 0.71", github: "bowerbird-app/RecordingStudio_accessible", tag: "v0.71.0"
# Accessible needs Trashable query helpers; pin for Bundler resolution only.
gem "recording_studio_metrics", "~> 0.12", github: "bowerbird-app/RecordingStudio_metrics", tag: "v0.12.0", require: false
gem "recording_studio_trashable", "~> 1.3", github: "bowerbird-app/RecordingStudio_trashable", tag: "v1.3.4", require: false
gem "recording_studio_duplicatable", github: "bowerbird-app/RecordingStudio_duplicatable"
```

Then run the installer if you want the initializer, YAML config, mount, and Tailwind source hints:

```bash
bundle install
bin/rails generate recording_studio:install
bin/rails generate recording_studio:migrations
bin/rails generate recording_studio_accessible:install
bin/rails generate recording_studio_accessible:migrations
bin/rails generate recording_studio_duplicatable:install
bin/rails db:migrate
```

The installer mounts the engine so host app views can use the built-in duplicate endpoint.
Install and configure `recording_studio_accessible` before using duplication so authorization is provided by `RecordingStudioAccessible.authorized?` from the extracted access addon.
Configure `RecordingStudioAccessible.configure { |c| c.access_actor_types = ["User"] }` (or your actor types) before granting access — blank allowlists reject new grants since Accessible 0.5.0.
If Recording Studio Accessible adds migrations for your app, make sure those migrations are installed and applied before you use duplication.
Recording Studio 7 uses the shared `recording_studio/default_layout` shell via `recording_studio_layout`. `flat_pack` tag `v0.5.42` supplies the page title and page nav that shell renders. That release reports `FlatPack::VERSION = "0.5.42"`. Hosts moving to FlatPack 0.2 or later remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.
Hosts MUST run the Recording Studio 7.4, 7.5, and 7.7 migrations (`add_recording_studio_recordings_root_type_creation_index`, `enforce_recording_studio_recording_root_invariant`, and `replace_recording_studio_recordings_root_index`). This gem's dummy app does not include those migrations.
`RecordingStudio.root_recording_for` only finds a root. Create one with `RecordingStudio.create_root_recording!(recordable, actor:)`.
Set `RecordingStudio.configuration.authorize_write` through Accessible (`AccessCreationContext` for Access grants, then `:edit` / `:admin` on the root). When `root_recording` is nil, allow a persisted user to create that root. Do not use `actor.present?`, a self-grant, or `allow_unauthorized_writes`.

Recording Studio 4 also installs a harden migration for unique root recordings and composite indexes. Run `recording_studio:migrations` and migrate before relying on writes under concurrency.

## Opting a model into duplication

Installing this gem does not enable duplication. Opt each recordable type in
with one host verb:

```ruby
class Page < ApplicationRecord
  recording_studio_recordable label: "Page", root: false, allowed_parent_types: ["Workspace"]
  RecordingStudio.enable_capability(:accessible, on: self)

  include RecordingStudio::Capabilities::Duplicatable.to(
    prefix: nil,
    suffix: " (Copy)",
    include_children: ["Comment"],
    exclude_children: nil
  )
end
```

`.to` is a thin wrapper around `RecordingStudio::Capabilities.include_for(:duplicatable, **options)`.
Parent rules stay on `recording_studio_recordable`. Option validation for `prefix:`, `suffix:`,
`include_children:`, and `exclude_children:` stays in this gem.

Bare `include RecordingStudioDuplicatable::Capabilities::Duplicatable` and `.with(...)` still work
as aliases of `.to`.

## Configuration

Global defaults:

```ruby
RecordingStudioDuplicatable.configure do |config|
  config.duplication_prefix = nil
  config.duplication_suffix = " (Copy)"
  config.duplication_rename_attribute = nil
  config.layout = nil
end
```

Recording Studio 4 requires every configured recordable to declare its hierarchy.
Root recordables use `root: true`; child recordables use `root: false` with
`allowed_parent_types`. Enable `:accessible` on recordables that should accept
direct access grants from Recording Studio Accessible.

Available options:

| Option | Description |
|---|---|
| `duplication_prefix` | Prefix added to a duplicate name/title |
| `duplication_suffix` | Suffix added to a duplicate name/title |
| `duplication_rename_attribute` | Force the rename attribute instead of auto-detecting `name`/`title` |
| `layout` | Layout for this gem's controllers. `nil` uses `RecordingStudio.configuration.layout`, then `"recording_studio/default_layout"`. `false` renders with no layout. A String is a layout name. A callable must be `->(controller:) { ... }` and return a String, `nil`, or `false`. |
| `include_children` | Only duplicate descendants of these recordable types |
| `exclude_children` | Duplicate descendants except these recordable types |
| `copy_rules` | Per-type rules for this duplication. Wins over the registry. See Copy rules. |

`RecordingStudioDuplicatable::ApplicationController` calls `recording_studio_layout { RecordingStudioDuplicatable.configuration.layout }`. `DuplicationsController` inherits that call. The engine ships no views and no home route. The dummy app renders the overview at `/engine_status`. Do not set `layout "recording_studio/default_layout"` on the engine controller. Invalid `config.layout` values raise `ArgumentError` when assigned.

Pass title and subtitle strings to `content_for` with `html_safe`. The default layout calls `to_s` on those slots. A string that was already escaped is escaped again, and an apostrophe shows up as a character entity.

This gem requires `recording_studio` `>= 7.0`, `< 8.0`, `recording_studio_accessible` `>= 0.44.0`, `< 1.0`, and, for the default layout, `flat_pack` `>= 0.1.315`. Pin `view_component` to `4.19.0` (`>= 4.14` and `< 5`) in the host Gemfile. Duplication authorization always goes through `RecordingStudioAccessible.authorized?`. There is no host authorization resolver. Hosts also need Recording Studio's `recording_studio_events.root_recording_id` migration before events are written.

## Usage

### Built-in controller and route

Once the engine is mounted, host app views can post directly to the gem:

```erb
<%= button_to "Duplicate",
  recording_studio_duplicatable.duplicate_recording_path(recording_id: recording.id),
  method: :post %>
```

The built-in controller:

- resolves the actor from your existing Recording Studio actor setup
- falls back to `Current.actor` when needed
- resolves the impersonator from your Recording Studio impersonator setup
- falls back to `Current.impersonator` when needed
- finds the recording without `unscoped`, requires Accessible `:view`, then relies on the duplication API's `RecordingStudioAccessible.authorized?` `:edit` check
- redirects back with a notice or alert

Make sure your host app keeps Recording Studio configured with the current actor, for example:

```ruby
RecordingStudio.configure do |config|
  config.actor = -> { Current.actor }
  config.impersonator = -> { Current.impersonator }
  config.require_recordable_declarations = true
end
```

The engine controller inherits from your host app `ApplicationController` when one is present, so existing authentication and current-actor callbacks continue to apply.

### Direct recording API

Duplicate from a recording when you want custom controller behavior:

```ruby
new_recording = recording.duplicate_in_place!(
  actor: current_user
)
```

### Service object

Or use the service object in your own controller/service:

```ruby
result = RecordingStudioDuplicatable::Services::DuplicationService.call(
  recording: recording,
  actor: current_user
)
```

The lower-level recording and service APIs remain available for apps that want custom redirects, response formats, or extra side effects.

`DuplicationService` inherits `RecordingStudio::Services::BaseService`. Register `before_service`, `after_service`, and `around_service` on `RecordingStudio.configuration.hooks`. Register `:after_duplicate` there too. The per-call `after_duplicate:` proc is unchanged.

## Behavior notes

- Duplication is wrapped in a transaction with row locking
- The actor must be authorized by `RecordingStudioAccessible.authorized?` to duplicate the target recording
- The capability must be enabled for the recordable type
- Child-copy filters apply recursively through the descendant tree
- The per-call `after_duplicate:` proc and the `:after_duplicate` hook run after the transaction completes. Register that hook with `RecordingStudio.configuration.hooks.on(:after_duplicate)`.

## What a copy includes

`duplicate_in_place!` copies the recording you pass, in place, under the same parent.

For that recording, and for each child the filters select:

1. Recording Studio's `duplicate_recordable` runs, so the core dup strategy still applies.
2. The configured prefix and suffix are applied to the name or title.
3. A callable copy rule runs, when one resolves for that type.
4. `save!` runs with validations. When the callable already persisted the copy, Duplicatable leaves that recordable in place.
5. `RecordingStudio.record!` writes a new recording with action `"duplicated"`.

Children stay uncopied until `include_children` or `exclude_children` is set on the call or on `Duplicatable.to`. A registered `:copy` rule does not turn children on. `include_children` selects those types. `exclude_children`, with no include list, selects every other child type. The same filters apply to descendants. A skipped child takes its descendants with it.

These child class names are left out even when a filter or a rule says to copy them: `Access`, `AccessBoundary`, `AccessConstraint`, `AccessRequest`, `AccessRule`, and `Grant`. A class name that ends in `Token` or `Secret` is left out too. That set is the grant, access-request, audience, token, and secret recordables from Recording Studio and Recording Studio Accessible. The recording you passed to `duplicate_in_place!` is still copied when its class is on that list. `:skip` on that top-level type is ignored for the same reason. A callable for that top-level type still runs.

`:edit` is required on the source recording, on its parent when it has one, and on each child that is copied. The built-in controller also requires `:view` before it will find the recording. A skipped child is not authorized. A denied `:edit` on a copied child raises `RecordingStudioDuplicatable::AccessDenied` and rolls the transaction back.

## Copy rules

Any gem can register a rule for a recordable type. Duplicatable stores the rule and runs it. It does not reference the gem that registered it.

```ruby
RecordingStudioDuplicatable.register_copy_rule("Comment", :copy)
RecordingStudioDuplicatable.register_copy_rule("Draft", :skip)
RecordingStudioDuplicatable.register_copy_rule("Page", lambda { |source_recordable:, source_recording:, copy:, context:|
  copy.status = "draft"
  copy
})
```

`:copy` is the path above. `:skip` leaves that child, and its descendants, out of the copy. A callable receives the source recordable, the source recording, the unsaved copy, and a context. `context.actor`, `context.root_recording`, and `context.parent_recording` are the actor and the place the copy is being recorded. For a child, the parent is the new parent recording. Return the copy, or `nil`, and Duplicatable calls `save!`. Return a recordable that is already persisted when the rule saves it itself.

`RecordingStudioDuplicatable.copy_rule_for("Page")` returns the registered rule, or `nil` when nothing is registered. `clear_copy_rules!` removes every registered rule. Registering the same type again replaces the previous rule.

A host can choose a rule for each type on one duplication. Keys are type names or classes. A per-call `copy_rules:` entry wins over `Duplicatable.to(copy_rules:)`, which wins over the registry. Hard-excluded child types stay excluded.

```ruby
include RecordingStudio::Capabilities::Duplicatable.to(
  include_children: ["Comment", "Section"],
  copy_rules: { "Section" => :skip }
)

recording.duplicate_in_place!(
  actor: current_user,
  include_children: ["Comment", "Section"],
  copy_rules: {
    "Comment" => lambda { |copy:, **|
      copy.body = ""
      copy
    }
  }
)
```

`DuplicationService.call` takes the same `copy_rules:` keyword. Rules on `Duplicatable.to` belong to the recordable type you duplicate. They apply to that recording and to the descendants selected for that call.

Copy rules run for the recording you duplicate and for each selected child. `:skip` applies to children. On the recording named by `duplicate_in_place!`, `:skip` is ignored and that recording is still copied. A callable on that type still runs, after `duplicate_recordable` and the rename, before `save!`.

## Internationalization

Customer-facing copy ships under `recording_studio.duplicatable.*` in
`config/locales/en.yml`. Every call site passes an English `default:` so a host
locale without a fallback never shows "translation missing".

Hosts override by defining the same nested keys in their own `config/locales`.
Service and capability raised messages stay English; the built-in controller
maps known access-denied English at flash render time. Configuration defaults
such as `" (Copy)"` stay raw because they are written into stored titles.

## Dummy app

The dummy app in `test/dummy/` demonstrates:

- Devise authentication
- `Current.actor` wiring
- explicit `recording_studio_accessible` installation for the extracted access addon and its `RecordingStudioAccessible.authorized?` authorization API
- seed/setup access grants through `RecordingStudioAccessible.bootstrap_owner_access!` (and `RecordingStudioAccessible.grant_access` for later members)
- the required Recording Studio Accessible install/migration flow before duplication is used
- root `Workspace` recording setup
- Cards that post to the gem-provided duplicate endpoint
- Recording Studio core default layout with Flatpack components
- the resulting duplicated workspace recordings in the UI
- home and show pages scoped to recordings the signed-in actor can `:view`

Dummy credentials (`test/dummy/config/credentials.yml.enc`) are encrypted with the shared RecordingStudio_* development master key. Set `RAILS_MASTER_KEY` or put that key in `test/dummy/config/master.key` (gitignored). Keep the encrypted file; do not generate a per-repo dummy key.

Run it with:

```bash
cd test/dummy
bundle install
bin/rails db:setup
bin/dev
```

Default login:

- `admin@admin.com`
- `Password`

## Cloud Agent boot

Cloud Agent Builds run `.cursor/install.sh`, then `.cursor/fetch-skills.sh`.
The install hook provisions a cold image. On a warm snapshot it skips apt,
ruby-build, db:prepare, and tailwind when Ruby, bundle, and Postgres are
already usable. If `RAILS_MASTER_KEY` is set, it writes gitignored
`test/dummy/config/master.key` so dummy credentials decrypt. Fetch-skills
always runs last. `.cursor/start.sh` starts PostgreSQL on each boot.
Rebuild with Draft off to load a new pack. See
[Cursor skills in Cloud Agents](docs/cursor-skills.md).

## Development

Run the main validation commands from the repository root:

```bash
bundle install
bundle exec rake test
bundle exec rubocop
```
