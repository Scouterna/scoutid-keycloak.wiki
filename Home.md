# ScoutID — Integrator Wiki

ScoutID is the identity service of [Scouterna](https://www.scouterna.se/) — Guides and Scouts of Sweden. It lets members sign in using their credentials from [Scoutnet](https://scoutnet.se), the national membership management system, giving scouts, leaders, and group administrators a single login across all digital services in the scout ecosystem. [Read more about Scouterna's digital services here.](https://www.scouterna.se/scout-ledare-kar/leda-kar/etjanster/)

ScoutID is built on [Keycloak](https://www.keycloak.org/) and supports both **OpenID Connect (OIDC)** and **SAML 2.0**. It replaces the earlier ScoutID implementation based on SimpleSAMLphp, with a more stable dependency base and better foundations for future development.

> [!IMPORTANT]
> ScoutID tries to stay close to Keycloak OIDC and SAML best practices
> to simplify setup with new services. However, we make two major deviations:
> - Email is not unique per user.
> - OIDC sub cannot be guaranteed to be persistent.
>
> In both cases the solution is to use our member id or preferred username that is unique and persistent.
> Most implementations allow matching on username or arbitrary fields, but for those
> that do not we have implemented workarounds, described in this wiki.
> Additionally, there is no standard for access and membership structures,
> so we define our own and add as optional field.

## Who this wiki is for

This wiki is aimed at **integrators** — anyone who wants to add ScoutID login to a service or tool. That includes:

- **Developers** building new applications or adding ScoutID as a login option to an existing one
- **Group admins** (kåradmin) setting up ScoutID for standard tools like Google Workspace or Microsoft 365

Some pages assume familiarity with OIDC or SAML. The guides under Group Admins are written for a less technical audience and will eventually be available in Swedish.

## Requesting a client
**We plan to open up for registration in September 2026. Until then you are recommended to use the development configuration locally, following instructions in the [scoutid-keycloak-provider](https://github.com/Scouterna/scoutid-keycloak-provider/tree/main) repository.**
ScoutID does not yet offer self-service client registration. To connect your service, send an email to **scoutid@scouterna.se** with the following information:

- **Service name** — what your application is called
- **Contact person** — name and email
- **Protocol** — OIDC or SAML
- **Redirect URI(s)** — the callback URL(s) your application will use
- **Scopes needed** — which user data you need (see [ScoutID Data Reference](ScoutID-Data-Reference))
- **Brief description** — what the service does and who will use it

You will receive a client ID and secret (for OIDC confidential clients) or the necessary SAML metadata.

> Self-service registration for standard setups is planned for the future.

## Environments

| Environment | Base URL |
|---|---|
| Development | `https://dev1.id.scouterna.se/realms/scoutid/` |
| Production | `https://id.scouterna.se/realms/scoutid/` |

The development environment is available for testing. Once we have verified the client type, we are ready to set it up on the production environment. See below for standard environments that we support right away.

## Wiki pages

**For developers:**
- [OIDC Integration](OIDC-Integration) — endpoints, flows, and client setup
- [SAML Integration](SAML-Integration) — SAML 2.0 setup via Keycloak
- [ScoutID Data Reference](ScoutID-Data-Reference) — scopes, claims, and the memberships object
- [Advanced Topics](Advanced-Topics) — custom `sub`, IdP hints, session time tradeoffs

**For group admins:**
- [Google Workspace](Google-Workspace)
- [Microsoft 365](Microsoft-365)
- [Joomla](Joomla)
- [Photoprism](Photoprism)

## About this wiki
> [!NOTE]
> This documentation is AI-generated and carefully human edited.
> The author, on behalf of Scouternas e-tjänstgrupp, is responsible for the accuracy of the information.