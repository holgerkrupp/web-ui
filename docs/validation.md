# web-ui: Validation guide

## First checks

Run the existing validation workflow and check empty/failed searches with keyboard and a narrow viewport.

- Use the repository's existing build instructions or CI entry point; do not invent a launch or test command.
- Repository workflows: [validate-apps.yml](../.github/workflows/validate-apps.yml).

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
