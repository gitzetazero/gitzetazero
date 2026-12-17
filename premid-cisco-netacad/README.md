# Cisco Networking Academy — PreMiD activity improvement

This is a local-development proposal for improving the official Cisco Networking Academy activity in PreMiD.

## Goals

- Detect the current NetAcad section from URL and page content.
- Show a useful course/activity title when it can be identified.
- Distinguish course browsing, learning content, assessments, grades, messages and calendar.
- Reset elapsed time on meaningful navigation.
- Avoid stale state when a selector is absent or a route is unknown.
- Keep the activity privacy-friendly: no account data, grades, answers or personal details are exposed.

## Source

The upstream activity is in [PreMiD/Activities](https://github.com/PreMiD/Activities/tree/main/websites/C/Cisco%20Networking%20Academy).

## Development

Clone the upstream repository or your fork, install Node.js 20+, run `npm install`, then use `npx pmd dev "Cisco Networking Academy"` with Activity Developer Mode enabled in the PreMiD extension.

The implementation should be validated against both `www.netacad.com` and `legacy.netacad.com`, because their page structures may differ.
