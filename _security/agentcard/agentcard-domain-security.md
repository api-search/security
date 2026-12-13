---
api_specs:
- filename: agentcard-identity-verification-api-openapi.yml
  format: yaml
  label: Agentcard Identity verification API
  slug: agentcard-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-identity-verification-api-openapi.yml
- filename: agentcard-member-cards-api-openapi.yml
  format: yaml
  label: Agentcard Member cards API
  slug: agentcard-member-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-member-cards-api-openapi.yml
- filename: agentcard-purchase-api-openapi.yml
  format: yaml
  label: Agentcard Purchase API
  slug: agentcard-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-purchase-api-openapi.yml
- filename: agentcard-authentication-api-openapi.yml
  format: yaml
  label: Agentcard Authentication API
  slug: agentcard-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-authentication-api-openapi.yml
- filename: agentcard-cards-api-openapi.yml
  format: yaml
  label: Agentcard Cards API
  slug: agentcard-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-cards-api-openapi.yml
- filename: agentcard-company-wallet-api-openapi.yml
  format: yaml
  label: Agentcard Company wallet API
  slug: agentcard-company-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-company-wallet-api-openapi.yml
- filename: agentcard-connect-api-openapi.yml
  format: yaml
  label: Agentcard Connect API
  slug: agentcard-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-connect-api-openapi.yml
- filename: agentcard-transactions-api-openapi.yml
  format: yaml
  label: Agentcard Transactions API
  slug: agentcard-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-transactions-api-openapi.yml
- filename: agentcard-user-balance-api-openapi.yml
  format: yaml
  label: Agentcard User balance API
  slug: agentcard-user-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-user-balance-api-openapi.yml
- filename: agentcard-users-api-openapi.yml
  format: yaml
  label: Agentcard Users API
  slug: agentcard-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-users-api-openapi.yml
- filename: agentcard-wallet-transfers-api-openapi.yml
  format: yaml
  label: Agentcard Wallet transfers API
  slug: agentcard-wallet-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-wallet-transfers-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: agentcard.sh
  spf: true
hosts:
- cert_expires: Jan 28 17:27:10 2027 GMT
  host: www.agentcard.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:27:10 2027 GMT
  host: docs.agentcard.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:27:10 2027 GMT
  host: api.agentcard.sh
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agentcard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentcard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agentcard
provider_slug: agentcard
slug: agentcard-domain-security
source_filename: agentcard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agentcard.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:27:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.agentcard.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:27:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.agentcard.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:27:10 2027 GMT\n  hsts: null\ndomains:\n- domain: agentcard.sh\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentcard/security/agentcard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Virtual Cards
- Card Issuing
- AI Agents
- Agentic Commerce
- MCP
- Fintech
- Wallets
- Visa
- A2A
---
