EB will only interact with SRAM if the SP is a SRAM-Service. SRAM-services are a different type of entity in Manage and will be included in the push to EB by Manage.

EB will interact with SRAM after the _aggregation of additional attributes_ and before the _Policy Decision Point is consulted_. See https://github.com/OpenConext/OpenConext-engineblock/blob/main/library/EngineBlock/Corto/Filter/Input.php#L92

Discussion point:
* Do we want the call from EB to SRAM to be a backend channel call or redirect in browser?
If all interaction is based on redirects then things like interrupt flow, continue URL are easier to implement, however it is more difficult to protect SRAM auth_proxy endpoint in case of redirect.

```mermaid
sequenceDiagram
    actor User
    participant SRAM Service
    participant OIDC-NG
    participant EngineBlock
    participant Identity Provider
    participant Attribute Aggregation
    participant SRAM
    participant PdP
    User->>SRAM Service: Visits
    SRAM Service->>OIDC-NG: Authorization URL
    OIDC-NG->>EngineBlock: SAML Authn Request Redirect 
    EngineBlock->>EngineBlock: Service-IdP Matrix
    EngineBlock->>EngineBlock: Show WAYF
    EngineBlock->>Identity Provider: Redirect to SingleSignOnService
    Identity Provider->>EngineBlock: SAML Authn Response
    EngineBlock->>EngineBlock: Sanitise IdP attributes 
    Note right of EngineBlock: Validations against Manage conf
    EngineBlock->>EngineBlock: Attribute manipulations
    EngineBlock->>Attribute Aggregation: ARP and User attributes 
    Note right of EngineBlock: External ARP Sources?
    Attribute Aggregation->>EngineBlock: Aggregated attributes
    EngineBlock->>SRAM: User attributes 
    Note right of EngineBlock: Is SRAM service?
    SRAM->>SRAM: Check valid User-Service 
    SRAM->>SRAM: Deny response
    Note left of SRAM: Deny reason
    SRAM->>SRAM: Interrupt logic
    Note left of SRAM: Service AUP / MFA 
    SRAM->>EngineBlock: Authorised / Continue redirect
    Note left of SRAM: Extra attributes
    EngineBlock->>PdP: User attributes 
    Note right of EngineBlock: PdP decision required?
    PdP->>EngineBlock: Policy decision
    EngineBlock->>EngineBlock: Apply ARP
    EngineBlock->>OIDC-NG: SAML Authn Response
    OIDC-NG->>SRAM Service: Redirect URL
    Note right of SRAM Service: code
    SRAM Service->>OIDC-NG: Token endpoint
    Note right of SRAM Service: Backend channel
    OIDC-NG->>SRAM Service: JWT token
    SRAM Service->>OIDC-NG: User Info Endpoint
    OIDC-NG->>SRAM Service: JSON User attributes
    SRAM Service->>User: 🙏🏻
```