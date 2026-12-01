# REA hardening fork

> **Not the official REA distribution.** This repository is an independent
> hardening fork of [`morluto/rea`](https://github.com/morluto/rea). It is not
> the canonical upstream project, and this fork does not claim that its releases,
> npm packages, MCP server configurations, plugins, or binaries are published or
> endorsed by upstream. For official REA releases and installation instructions,
> use [`morluto/rea`](https://github.com/morluto/rea), [`rea.tools`](https://rea.tools/),
> and the upstream [`rea-agents` npm package](https://www.npmjs.com/package/rea-agents).
>
> Do not run `npx`, MCP setup commands, plugins, or binaries from this fork unless
> you have reviewed the source revision and independently verified the artifact's
> provenance, signature, and checksum. Repository names, copied documentation,
> badges, and version strings do not establish authenticity.

This repository contains the implementation and build assets, including `src/`,
`scripts/`, `package.json`, TypeScript build configuration, and tests. The claim
that the repository is documentation-only is incorrect. Review the fork's actual
source tree and changes before building or using it.

## Fork-specific references

- [Fork identity and provenance notice](FORK_NOTICE.md)
- [Security policy and vulnerability reporting](SECURITY.md)
- [Supply-chain and distribution requirements](SECURITY-SUPPLY-CHAIN.md)
- [Pinned third-party engines and checksums](third_party/README.md)
- [Website source and preview instructions](website/README.md)

## Development checks

Use the Node.js version pinned in `.nvmrc`, install the lockfile-pinned
requirements, and run the relevant checks before proposing changes. For example:

```sh
npm ci
npm run licenses:check
npm run check:ci:fast
```

Website translations and rendering have additional Python dependencies and
checks documented in [`website/README.md`](website/README.md). Avoid publishing
artifacts from this fork as official REA releases.

REA is provided under the [MIT License](LICENSE), with third-party components
remaining under their respective licenses; see
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
