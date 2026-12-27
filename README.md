# TriageCrew Security

A peer agentic website for the [Open Agentic Web Challenge](https://cognizant-agenticweb.devpost.com/),
publishing the `security_review` agent network as data only:

- [`agent-manifest.json`](agent-manifest.json) — published networks index
- [`networks/security_review.network.json`](networks/security_review.network.json) —
  vulnerability pattern scan + dependency audit (Neuro SAN JSON schema)

There is no server-side runtime here. A caller site such as
[TriageCrew](https://johnars0120.github.io/triagecrew/) fetches this definition
after user consent, validates it, and runs it locally in the caller's browser
under the caller's router and execution limits. This site never receives the
caller's API key or private context.

Peer-network URL:

```
https://johnars0120.github.io/triagecrew-security/security_review
```

Conforms to the [Minimum Viable Specification for a Worldwide Agentic Web
(MVP Profile 0.3)](https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/worldwide_agentic_web_mvp_spec.md).
