# DSH Desktop profile fix — 2026-12-27

This records the local `desktop` profile repair that made the Shopfloor Skill card appear in Skill Shelf after updating the installed plugin to `@mraibo/dsh-shopfloor`.

## Problem

The plain manual update of the installed package added `@mraibo/dsh-shopfloor` to the profile dependencies and to `generationProjection`, but the profile still had:

- `@mraibo/dsh-shopfloor` in `disabled` in `profiles/desktop/.dsh-market/state.json`;
- no `@mraibo/dsh-shopfloor` in `dsh.profile.bundles` in `profiles/desktop/package.json`.

The profile projector omits disabled packages from `dsh.profile.bundles`, so the host plugin and its `shopfloor-skill-filesystem` entry did not load. Skill Shelf showed 83 skills without `shopfloor`.

## Applied fix

Relative to the DSH Desktop harness directory (`%APPDATA%\dsh-desktop\harness`):

```diff
--- a/profiles/desktop/package.json
+++ b/profiles/desktop/package.json
@@ -52,6 +52,7 @@
         "@deepseek-ai/dsh-experimental-inspector-profile",
         "@liustack/modlens",
         "@modusensus/dsh-mneme",
+        "@mraibo/dsh-shopfloor",
         "@nonamelego/dsh-catppuccin",
         "@tt-a1i/archify-dsh",
         "@wxg-prc-cpg/dsh-weknora",
```

```diff
--- a/profiles/desktop/.dsh-market/state.json
+++ b/profiles/desktop/.dsh-market/state.json
@@ -1 +1 @@
-{"disabled":["dsh-mobile-plugin","@mraibo/dsh-shopfloor"],"groups":{},"groupOrder":[],"region":"global","regionAuto":true,"installTimes":{"dsh-our-free-model":{"installedAt":"2026-12-16T21:35:17.431Z","updatedAt":"2026-12-16T21:35:17.431Z"},"dsh-swarm-orchestrator":{"installedAt":"2026-12-17T06:15:21.528Z","updatedAt":"2026-12-17T06:15:21.528Z"}}}
+{"disabled":["dsh-mobile-plugin"],"groups":{},"groupOrder":[],"region":"global","regionAuto":true,"installTimes":{"dsh-our-free-model":{"installedAt":"2026-12-16T21:35:17.431Z","updatedAt":"2026-12-16T21:35:17.431Z"},"dsh-swarm-orchestrator":{"installedAt":"2026-12-17T06:15:21.528Z","updatedAt":"2026-12-17T06:15:21.528Z"}}}
```

The installed profile keeps `@mraibo/dsh-shopfloor` `0.4.0` in generation `mraibo+dsh-shopfloor+0.4.0+563c3d08e145`; npm `latest` is `0.4.1`. A DSH Desktop restart is required after changing the profile.

## Verification

- Both JSON files parse after the edit.
- After restarting DSH Desktop, the startup log had no Skill/plugin errors for Shopfloor, and the user confirmed that the `shopfloor` card appeared in Skill Shelf.
- `npm view @mraibo/dsh-shopfloor dist-tags.latest` reports `0.4.1`; republishing 0.4.1 is not needed.

## Note: two Skills named `shopfloor`

The plugin ships `skills/shopfloor/SKILL.md`, but a user-level Skill named `shopfloor` also exists at `C:\Users\crown\.agents\skills\shopfloor\SKILL.md` (v2.8.0). DSH's `SkillRegistry` assigns `user-agents` rank 500 and `bundled` rank 600; with equal names the lower rank wins and the bundled Skill is discarded. As a result `/shopfloor` runs the user-level Skill, not the plugin's bundled guardian Skill. To have `/shopfloor` invoke the bundled Skill, one of the two Skills has to be renamed (or the user-level one disabled); the plugin does not override the registry priority.
