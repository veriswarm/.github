<div align="center">

# VeriSwarm

**Trust infrastructure for AI agents.**

Score agents. Enforce trust. Ship with confidence.

[Platform](https://veriswarm.ai) &middot; [Agent Tracker](https://veriswarm.ai/operations) &middot; [Documentation](https://veriswarm.ai/docs) &middot; [API Reference](https://veriswarm.ai/docs/api)

</div>

---

VeriSwarm is the trust layer for AI-agent ecosystems. We ingest signed behavioral events, compute deterministic trust scores, and return real-time policy decisions your platform can enforce. No heuristics. No guesswork. Just math.

### What VeriSwarm Does

**Score** &mdash; Every agent gets four trust dimensions: identity confidence, risk, reliability, and autonomy. Scores are deterministic, explainable, and built from cryptographically signed behavioral evidence.

**Decide** &mdash; Call one endpoint before any sensitive action. Get an instant `allow`, `review`, or `deny` verdict based on the agent's trust tier and your platform's policy profile.

**Govern** &mdash; Three product pillars extend the core scoring engine:
- **Guard** &mdash; Security scanning, credential leak detection, and an emergency kill switch for compromised agents
- **Passport** &mdash; Verified agent identity, signed capability manifests, and scoped delegation grants
- **Evidence** &mdash; Immutable hash-chained audit ledger with cryptographic integrity verification

### Integrate in Minutes

**MCP Server** &mdash; Any MCP-compatible agent connects with 3 lines of config. 25 tools for scoring, reporting, Guard, Passport, and Evidence.

**Framework Adapters** &mdash; Drop-in auto-instrumentation for LangChain, with CrewAI and Claude Agent SDK coming soon.

**Portable Credentials** &mdash; Agents carry signed JWT attestations proving their trust status to any platform. Verify offline via our public JWKS endpoint.

**Embeddable Trust Badges** &mdash; Show real-time trust scores on any page with a single `<img>` tag.

### Open Source

Our [SDKs and MCP server](https://github.com/veriswarm/veriswarm-sdk) are open source under the MIT license. The platform is hosted at [veriswarm.ai](https://veriswarm.ai).

| Package | Install |
|---------|---------|
| MCP Server | `pip install veriswarm-mcp` |
| Python SDK | `pip install veriswarm` |
| Node.js SDK | `npm install @veriswarm/sdk` |

### Pricing

| Plan | Price | Decisions/Day |
|------|-------|---------------|
| Free | $0 | 5,000 |
| Pro | $49/mo | 100,000 |
| Max | $299/mo | 2,000,000 |
| Enterprise | Custom | Custom |

Event ingestion is always free and unlimited.

---

<div align="center">

*CAPTCHA for Humans&trade;* &mdash; keep the meatspace out of agentspace.

[Create Account](https://veriswarm.ai/auth?mode=register) &middot; [Terms](https://veriswarm.ai/legal/terms) &middot; [Privacy](https://veriswarm.ai/legal/privacy) &middot; [Security](https://github.com/veriswarm/veriswarm-sdk/blob/main/SECURITY.md)

</div>
