# Contributing

Thanks for reading the proposals closely. The contracts are unaudited, so careful criticism is the most useful contribution.

## Ways to contribute

- **Discuss an idea** before writing it. Use the "MIP idea" issue template.
- **Write a MIP.** Follow the steps in [README.md](README.md) and [MIP-1](mips/mip-0001.md), using [mip-template.md](mip-template.md).
- **Review a draft.** Comment on open pull requests. Point out gaps, wrong assumptions and unclear wording.
- **Fix small things** such as typos and broken links directly with a pull request.
- **Report a security problem** privately. Do not open a public issue. See [SECURITY.md](SECURITY.md).

## Pull request process

1. Fork the repository and create a branch.
2. One MIP per pull request.
3. Name the file `mips/mip-NNNN.md`. Editors assign the number, so use a placeholder such as `mip-9999.md` until then.
4. Run `scripts/check-frontmatter.sh` before opening the pull request. It checks the required fields, the status, category and date values, that the number matches the file name, and that every MIP listed in `requires` exists.
5. Run `scripts/check-sections.sh`. It checks that the MIP has the required sections in the order set by [MIP-1](mips/mip-0001.md), with an optional Copyright section at the end.
6. Run `scripts/check-index.sh`. It checks that the README index lists every MIP once, with the title, category and status from its front matter. Add a row for your MIP to the index in the pull request. Editors correct the number when they assign it, and update the row when a status changes.
7. Run `scripts/check-links.sh`. It checks that every relative link in the Markdown files points at a file that exists.
8. Run `scripts/check-dashes.sh`. It checks that no Markdown, YAML or shell file contains an em dash.
9. A maintainer reviews. Substantive changes may need discussion in the pull request before merging.

### Before you ask for review

- [ ] The Abstract can be understood without reading the rest.
- [ ] The Motivation names the problem, not only the solution.
- [ ] Every value that is not decided is written as a symbol or "to be specified".
- [ ] Normative statements use MUST, SHOULD and MAY.
- [ ] Security considerations say who is affected, what an admin could do, and what happens to existing pools.
- [ ] Open questions list what the MIP does not settle.
- [ ] Links to the spec and to other MIPs work.

## Style guide

- **Plain first, technical second.** Short sentences. Explain terms on first use.
- **Honest status.** Mark designs as designs. Never describe a draft as audited, deployed or decided.
- **No invented numbers.** No volume, price, user or date figures unless they come from a cited, reproducible source. Use symbols for parameters that are not decided. Worked examples must be labelled as examples.
- **Unspecified means unspecified.** If something is undecided, write "to be specified" and list it under Open questions.
- **Consistent names.** Use the terms in the [protocol spec glossary](https://github.com/MemesPool/protocol-spec/blob/main/docs/glossary.md). The project name is written "Memes Pool".
- **One idea per MIP.** If a proposal has two parts that could be accepted separately, split it into two MIPs and link them with `requires`.
- **Punctuation.** Use commas, colons and periods. Do not use em dashes.
- **Keywords.** Where normative language is needed, use MUST, SHOULD and MAY in capitals with their usual meaning.

## Code of Conduct

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing you agree that your contribution is released under CC0 1.0, the same as the rest of the repository.
