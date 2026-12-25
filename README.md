# Enterprise Zero Trust Network Access (ZTNA) Implementation

**Project period:** September - November 2026  
**Domain:** Network Security, Zero Trust, Secure Remote Access

## Project overview

Designed and implemented a ZTNA solution to move from broad VPN-based access toward identity-aware, resource-specific remote access. The solution combines FortiGate access enforcement, FortiClient EMS endpoint posture, and Microsoft Entra ID identity services.

## Objectives

- Limit remote access to authorized resources instead of broad network access.
- Use directory-based identity, group membership and endpoint posture in access decisions.
- Support secure connectivity to required enterprise applications and corporate file services.

## Technology stack

| Component | Technology |
| --- | --- |
| Access enforcement | FortiGate NGFW, ZTNA access proxy |
| Endpoint posture | FortiClient EMS, compliance tags |
| Identity | Microsoft Entra ID, SAML, Active Directory |
| Enterprise dependencies | DNS, Kerberos, SMB, DFS |

## Conceptual architecture

~~~mermaid
flowchart LR
    E[Managed remote endpoint] -->|Identity authentication| I[Microsoft Entra ID]
    E -->|Endpoint telemetry| M[FortiClient EMS]
    E -->|Resource-specific request| G[FortiGate ZTNA gateway]
    I -->|Identity context| G
    M -->|Posture and compliance context| G
    G -->|Policy-controlled access| R[Authorized corporate resources]
~~~

This is a simplified conceptual architecture, not a production topology.

## Implementation

1. Integrated endpoint management and identity services with the access gateway.
2. Defined access policies for authorized user groups and resource categories.
3. Configured endpoint posture tags as an additional authorization criterion.
4. Implemented application-specific access to internal resources and validated service dependencies.
5. Diagnosed endpoint registration, SAML identity attribute mismatches, authentication loops and application connectivity.

## Validation and results

- Verified access for initial authorized user groups and corporate resources, including DFS file shares.
- Investigated authentication and endpoint posture behavior when troubleshooting connection issues.
- Enabled resource-specific remote access in the implemented scope and improved access granularity.
- Incorporated user identity and endpoint security posture into remote-access decisions.

## Confidentiality

This public portfolio case study excludes production gateway addresses, internal domains, group names, credentials, certificates, configurations and specific network topology.
