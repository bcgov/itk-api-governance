# Contributing

Contributions are welcome, including fixes, new or improved rules, and additional style guides.

For a new style guide or a change that affects existing rules, please
[open an issue](https://github.com/bcgov/itk-api-governance/issues) first to discuss it. A stricter
rule can cause API specifications that pass today to fail.

## How Style Guides Are Made

Style guides are generated from Spectral rulesets, so the ruleset is always the source. Do not edit
these files by hand, because the build overwrites them:

- `dist/spectral/`
- `techdocs/api-style-guides/docs/*-style-guide.md`

See the [README](README.md#development) for details on the build, custom functions, SDX scope
namespaces, and running tests.

## Set Up

You need Node.js and npm. Install the dependencies from the repository root:

```bash
npm ci
```

## Add A Style Guide

1. Create `__main__/src/yaml/spectral/<name>-ruleset.yaml`. The file name must end in
   `-ruleset.yaml` for a style guide to be generated. Extend an existing ruleset, such as
   `./basic-ruleset.yaml`, where you can.
2. Document the rules in the ruleset's comments, as described in
   [Write The Ruleset Comments](#write-the-ruleset-comments).
3. Add tests under `__tests__/src/js/` that cover valid and invalid documents for each new rule.
4. Run `npm run build` to generate the ruleset and its style guide, then `npm test`. The tests run
   against the generated rulesets in `dist/spectral/`, so build first.
5. Add `<name>-style-guide.md` to `nav` in
   [mkdocs.yml](techdocs/api-style-guides/mkdocs.yml).
6. Describe the guide and who should use it under "Available Guides" and "Choosing A Ruleset" in the
   [API Style Guides overview](techdocs/api-style-guides/docs/index.md), and add it to the list in the
   [README](README.md).

## Change An Existing Rule

Edit the ruleset in `__main__/src/yaml/spectral/`, update its comments and tests, then run
`npm run build` and `npm test`. Rules can be inherited by other rulesets, so check the effect on each
ruleset that extends the one you changed.

## Write The Ruleset Comments

The style guide is built from the comments in the ruleset file:

```yaml
# Title: Example Style Guide
# An introduction to the style guide.
extends: ./basic-ruleset.yaml

rules:
  # Section: Contact Information
  # An introduction to this group of rules.

  # Every API must name a contact.
  #
  # Valid example:
  # ```yaml
  # info:
  #   contact:
  #     name: Example Team
  # ```
  #
  # Invalid example:
  # ```yaml
  # info:
  #   title: Example API
  # ```
  example-info-contact:
    description: The info object must have a contact.
    severity: error
    given: $.info
    then:
      field: contact
      function: truthy
```

- Every rule must come after a `# Section:` comment, or it is left out of the style guide.
- Leave a blank line between the section introduction and the first rule's comments.
- Put a rule's comments directly above the rule. Explain why the rule exists and how to fix a
  violation, not only what it checks.

## Open A Pull Request

Open the pull request against `test`. Include the source ruleset, the tests, and the generated files
in `dist/spectral/` and `techdocs/api-style-guides/docs/`.

Every build updates the `# Generated:` timestamp in all of the generated rulesets. Leave out files
where the timestamp is the only change.

Merging to `test` publishes the TechDocs to the DevHub dev environment for checking. A maintainer then
merges `test` into `main`, which publishes them to production.

Ruleset changes become available to API teams with the next ruleset release. See
[Ruleset Versions](techdocs/api-style-guides/docs/index.md#ruleset-versions).
