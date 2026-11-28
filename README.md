# Timothy Munro Roberts · Selected engineering work

I lead architecture and technology delivery for systems that connect software, infrastructure, and business operations. These two examples show the problems I worked on, the design decisions behind them, and what you can inspect publicly.

## OrcheSphere · A permissioned API for applications and AI clients

**My role:** I lead architecture and technology delivery at Platformz. I worked on making OrcheSphere's developer surface usable for applications and AI clients that act within a person's existing permissions.

**Design:** A registered client uses OAuth authorization code with PKCE and requests explicit scopes. The service still checks the consenting user's current company and service permissions on every request. The public examples show how to validate the callback, exchange the code, and read the workspaces the user can access. Submission of a verification job also requires an idempotency key. That gives callers a supported way to identify a retry of the same submission while keeping automatic mutation retries out of the proxy.

**Review the work:** Start with the [public repository](https://github.com/Platformzus/orchesphere-api), then see the [OpenAPI contract](https://api.orchesphere.ai/openapi.json), [OAuth client example](https://github.com/Platformzus/orchesphere-api/blob/main/examples/oauth-client.mjs), and [public tests](https://github.com/Platformzus/orchesphere-api/tree/main/tests). The repository documents how to run its tests locally with Node.js and synthetic requests.

## FUR4 / Platformz · Omnichannel commerce and fulfillment

**My role:** As CEO of Platformz and COO/CTO of FUR4, I led the technical work with the team building the operating infrastructure for FUR4's marketplace and fulfillment expansion.

**Design:** Marketplace and retailer integrations connected to a shared operating layer for catalog, orders, invoicing, dealer workflows, and fulfillment. One integration had to support both Chewy's first-party retail process and its third-party marketplace process. We connected both through a hybrid EDI integration while using ShipBob for fulfillment.

**Outcome:** ShipBob documented 15 live marketplaces and a seven-week Chewy integration in its [published case study](https://www.shipbob.com/blog/fur4-platformz/), which includes my account of the architecture decisions and implementation.

[Personal site](https://timothymunroroberts.com/) · [GitHub](https://github.com/Platformzus)
