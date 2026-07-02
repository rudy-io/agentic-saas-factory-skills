# Attribution

This repository packages a public, cleaned-up version of an agentic SaaS-building workflow used by Rudy Molinillo / NXUS.

## Internal Workflow Inspiration

- `boucle-autonome` is adapted from a private autonomous loop protocol used to make agents work against explicit, verifiable success criteria.
- `saas-factory` is adapted from a private SaaS factory workflow used for market scoring, MVP specification, and go/no-go decisions.

All private paths, secrets, credentials, server details, project-specific assumptions, and customer data were removed.

## DeepSec Inspiration

The `deepsec-security-gate` skill is a defensive security checklist inspired by the public idea of using dedicated security skills for AI-generated applications.

No exploit code, private DeepSec content, or third-party proprietary text is included.

Useful references:

- Vercel Labs `deepsec` repository: https://github.com/vercel-labs/deepsec
- Vercel announcement: https://vercel.com/blog/introducing-deepsec-find-and-fix-vulnerabilities-in-your-code-base
- Defensive OpSec Operating Standard for Agentic Security Review: https://www.deepsec-skill.dev/

License note:

- Vercel Labs `deepsec` is Apache-2.0.
- `deepsec-skill.dev` describes its standard as MIT-licensed.
- This repository does not copy their code, scanner, matchers, private data, or proprietary text. It only adopts the general defensive idea that agentic builders should run a structured security review before shipping.

## License

This repository is released under the MIT License.
