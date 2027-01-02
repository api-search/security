---
api_specs:
- filename: sinapsi-wiki-account-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Account API
  slug: sinapsi-wiki-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-account-api-openapi.yml
- filename: sinapsi-wiki-allegati-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Allegati API
  slug: sinapsi-wiki-allegati-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-allegati-api-openapi.yml
- filename: sinapsi-wiki-auth-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Auth API
  slug: sinapsi-wiki-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-auth-api-openapi.yml
- filename: sinapsi-wiki-billing-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Billing API
  slug: sinapsi-wiki-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-billing-api-openapi.yml
- filename: sinapsi-wiki-invites-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Invites API
  slug: sinapsi-wiki-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-invites-api-openapi.yml
- filename: sinapsi-wiki-oauth-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki OAuth API
  slug: sinapsi-wiki-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-oauth-api-openapi.yml
- filename: sinapsi-wiki-opzioni-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Opzioni API
  slug: sinapsi-wiki-opzioni-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-opzioni-api-openapi.yml
- filename: sinapsi-wiki-paid-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Paid API
  slug: sinapsi-wiki-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-paid-api-openapi.yml
- filename: sinapsi-wiki-public-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Public API
  slug: sinapsi-wiki-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-public-api-openapi.yml
- filename: sinapsi-wiki-spaces-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Spaces API
  slug: sinapsi-wiki-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-spaces-api-openapi.yml
- filename: sinapsi-wiki-verifica-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Verifica API
  slug: sinapsi-wiki-verifica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-verifica-api-openapi.yml
- filename: sinapsi-wiki-well-known-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki .well Known API
  slug: sinapsi-wiki-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sinapsi.wiki
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 07:20:37 2027 GMT
  host: www.sinapsi.wiki
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sinapsi.wiki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sinapsi.wiki, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sinapsi.wiki
provider_slug: sinapsi-wiki
slug: sinapsi-wiki-domain-security
source_filename: sinapsi-wiki-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sinapsi.wiki\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:20:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sinapsi.wiki\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sinapsi-wiki/security/sinapsi-wiki-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Memory
- MCP
- Knowledge Base
- Wiki
- Collaboration
- REST API
---
