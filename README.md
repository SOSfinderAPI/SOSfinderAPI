<a href="https://www.sosfinder.com"><img src="assets/banner.png" alt="SOSfinder: every state's business registry through one API. A map of the US shows company records in all 50 states and DC, and UCC liens in 32 of them."></a>

Every US state keeps its own business registry, on its own website, in its own format. SOSfinder searches them all and answers in one format.

```bash
curl 'https://api.sosfinder.com/search?state=CO&business_name=Ball%20Corporation' \
  -H "x-api-key: $SOS_API_KEY"
```

```jsonc
// bestMatch, shortened
{
  "name": "BALL CORPORATION",
  "status": "Good Standing",
  "entityType": "Foreign Corporation",
  "formationDate": "01/09/1956",
  "jurisdiction": "Indiana",
  "registeredAgentName": "C T CORPORATION SYSTEM"
}
```

**[Get a free API key](https://www.sosfinder.com/signup)**: 50 lookups a month, no card.

## Start here

| You want to | Go to |
|---|---|
| Ask Claude, ChatGPT or Cursor about a company | [sosfinder-mcp](https://github.com/SOSfinderAPI/sosfinder-mcp) |
| Check companies from Python, or from your terminal | [sosfinder-python](https://github.com/SOSfinderAPI/sosfinder-python) |
| Check companies from JavaScript or TypeScript | [sosfinder-node](https://github.com/SOSfinderAPI/sosfinder-node) |
| Use another language, or Postman | [sosfinder-openapi](https://github.com/SOSfinderAPI/sosfinder-openapi) |
| Find a state's own search page, for free | [secretary-of-state-business-search](https://github.com/SOSfinderAPI/secretary-of-state-business-search) |

## What you can check

- **Is this company real and active?** Status, formation date, registered agent, addresses and officers, from all 50 states and DC.
- **Who already has a claim on its assets?** UCC liens in 32 states, with the lender, the lapse date and every amendment.
- **Is it, or anyone behind it, on a sanctions list?** OFAC, other US, UN and UK lists.
- **Can we onboard them?** A KYB report runs all three and answers clear, review or fail.

States publish different things, so some records have no officers or registered agent. Sanctions hits are potential matches for a person to review.

## Talk to us

Ask a question or request a feature in [Discussions](https://github.com/SOSfinderAPI/SOSfinderAPI/discussions), or write to support@sosfinder.com.

[Website](https://www.sosfinder.com) · [Docs](https://www.sosfinder.com/docs) · [Pricing](https://www.sosfinder.com/pricing) · [X](https://x.com/SOSfinderAPI)

<sub>SOSfinder is not affiliated with any government agency.</sub>
