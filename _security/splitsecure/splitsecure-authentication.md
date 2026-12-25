---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: SplitSecure Authentication
name_suffix: Authentication
oauth_flows: []
overview: SplitSecure declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: SplitSecure
provider_slug: splitsecure
scheme_count: 6
schemes:
- description: A machine presents the OIDC token its platform already gives it (GitHub Actions, GitLab CI/CD, CircleCI, Google Cloud, HCP Terraform, Buildkite, AWS, or a custom OIDC identity provider); a binding names the issuer, subject and claims allowed to act as the service account. "There is no secret to store or rotate." An account holds up to 20 bindings.
  docs: https://docs.splitsecure.com/organization/service-accounts.md
  id: service-account-workload-identity
  type: openIdConnect
  used_by:
  - s2 CLI
  - Terraform provider
  - CloudFormation resource types
- description: Register the public half of a key pair on the service account; the machine signs with the private half (PEM private key, e.g. SPLITSECURE_PRIVATE_KEY with SPLITSECURE_KEY_ID for Terraform). "Use it only where no platform gives the machine a token."
  docs: https://docs.splitsecure.com/infrastructure-as-code/terraform/get-started.md
  id: service-account-key
  type: signature
- description: s2 auth login opens the Web App to approve the sign-in; over SSH or headless it prints an address and code (s2 auth login --device-code).
  docs: https://docs.splitsecure.com/cli/macos.md
  id: cli-user-sign-in
  type: browser-device-flow
- description: 'The remote MCP server (Streamable HTTP) signs agents in with OAuth; "Leave the client ID and the secret empty: the agent registers itself" (dynamic client registration). The user approves organization access in the Web App.'
  docs: https://docs.splitsecure.com/organization/connect-ai-agent.md
  id: mcp-oauth
  type: oauth2
- description: Per-identity-pool SCIM token pasted into the IdP as the bearer token; shown once, never expires, revoked by deletion.
  docs: https://docs.splitsecure.com/organization/scim.md
  id: scim-bearer-token
  scheme: bearer
  type: http
- description: StepAuth service providers sign each request with a keyset (ed25519 and ml-dsa-65 keys shown in the hub metadata) registered at the hub; the hub signs decisions that the SDK verifies. Unregistered senders get unknown_sender / invalid_signature (401).
  docs: https://docs.splitsecure.com/stepauth/service-provider-reference.md
  id: stepauth-signed-envelope
  type: signature
slug: splitsecure-authentication
source_filename: splitsecure-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.splitsecure.com/organization/service-accounts.md\ndocs: https://docs.splitsecure.com/organization/service-accounts.md\nname: SplitSecure authentication\nnote: No OpenAPI is published (the contract is Protocol Buffer / Connect-RPC in github.com/splitsecure/apis), so this profile is read from the docs, not derived from securitySchemes. Not probed.\nschemes:\n- id: service-account-workload-identity\n  type: openIdConnect\n  description: A machine presents the OIDC token its platform already gives it (GitHub Actions, GitLab CI/CD, CircleCI, Google Cloud, HCP Terraform, Buildkite, AWS, or a custom OIDC identity provider); a binding names the issuer, subject and claims allowed to act as the service account. \"There is no secret to store or rotate.\" An account holds up to 20 bindings.\n  used_by: [s2 CLI, Terraform provider, CloudFormation resource types]\n  docs: https://docs.splitsecure.com/organization/service-accounts.md\n\
  - id: service-account-key\n  type: signature\n  description: Register the public half of a key pair on the service account; the machine signs with the private half (PEM private key, e.g. SPLITSECURE_PRIVATE_KEY with SPLITSECURE_KEY_ID for Terraform). \"Use it only where no platform gives the machine a token.\"\n  docs: https://docs.splitsecure.com/infrastructure-as-code/terraform/get-started.md\n- id: cli-user-sign-in\n  type: browser-device-flow\n  description: s2 auth login opens the Web App to approve the sign-in; over SSH or headless it prints an address and code (s2 auth login --device-code).\n  docs: https://docs.splitsecure.com/cli/macos.md\n- id: mcp-oauth\n  type: oauth2\n  description: 'The remote MCP server (Streamable HTTP) signs agents in with OAuth; \"Leave the client ID and the secret empty: the agent registers itself\" (dynamic client registration). The user approves organization access in the Web App.'\n  docs: https://docs.splitsecure.com/organization/connect-ai-agent.md\n\
  - id: scim-bearer-token\n  type: http\n  scheme: bearer\n  description: Per-identity-pool SCIM token pasted into the IdP as the bearer token; shown once, never expires, revoked by deletion.\n  docs: https://docs.splitsecure.com/organization/scim.md\n- id: stepauth-signed-envelope\n  type: signature\n  description: StepAuth service providers sign each request with a keyset (ed25519 and ml-dsa-65 keys shown in the hub metadata) registered at the hub; the hub signs decisions that the SDK verifies. Unregistered senders get unknown_sender / invalid_signature (401).\n  docs: https://docs.splitsecure.com/stepauth/service-provider-reference.md\nhistory: 'Terraform provider 2.0.0 (2026-11-17) - \"Service account sign-in and the vault API replace API keys.\"'\n"
source_yaml_url: https://artifacts.apis.io/splitsecure/authentication/splitsecure-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Privileged Access Management
- Security
- Identity
- Secrets Management
- Just-In-Time Access
- Digital Asset Custody
---
