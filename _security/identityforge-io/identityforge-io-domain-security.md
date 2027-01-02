---
api_specs:
- filename: identityforge-io-auth-api-openapi.yml
  format: yaml
  label: Identity Forge Auth API
  slug: identityforge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-auth-api-openapi.yml
- filename: identityforge-io-brand-projects-api-openapi.yml
  format: yaml
  label: Identity Forge Brand Projects API
  slug: identityforge-io-brand-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-brand-projects-api-openapi.yml
- filename: identityforge-io-collections-api-openapi.yml
  format: yaml
  label: Identity Forge Collections API
  slug: identityforge-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-collections-api-openapi.yml
- filename: identityforge-io-design-kits-api-openapi.yml
  format: yaml
  label: Identity Forge Design Kits API
  slug: identityforge-io-design-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-design-kits-api-openapi.yml
- filename: identityforge-io-discovery-api-openapi.yml
  format: yaml
  label: Identity Forge Discovery API
  slug: identityforge-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-discovery-api-openapi.yml
- filename: identityforge-io-naming-api-openapi.yml
  format: yaml
  label: Identity Forge Naming API
  slug: identityforge-io-naming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-naming-api-openapi.yml
- filename: identityforge-io-versioning-api-openapi.yml
  format: yaml
  label: Identity Forge Versioning API
  slug: identityforge-io-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-versioning-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: identityforge.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 09:41:23 2027 GMT
  host: identityforge.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Identity Forge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Identity Forge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Identity Forge
provider_slug: identityforge-io
slug: identityforge-io-domain-security
source_filename: identityforge-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: identityforge.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:41:23 2027 GMT\n  hsts: false\ndomains:\n- domain: identityforge.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/identityforge-io/security/identityforge-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Design Systems
- Design Tokens
- Branding
- AI Agents
- MCP
- Developer Tools
- Domain Names
---
