---
api_specs:
- filename: heyresearch-xyz-agents-api-openapi.yml
  format: yaml
  label: HEY Research Lab Agents API
  slug: heyresearch-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-agents-api-openapi.yml
- filename: heyresearch-xyz-contracts-api-openapi.yml
  format: yaml
  label: HEY Research Lab Contracts API
  slug: heyresearch-xyz-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-contracts-api-openapi.yml
- filename: heyresearch-xyz-evidence-api-openapi.yml
  format: yaml
  label: HEY Research Lab Evidence API
  slug: heyresearch-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-evidence-api-openapi.yml
- filename: heyresearch-xyz-hey-api-openapi.yml
  format: yaml
  label: HEY Research Lab Hey API
  slug: heyresearch-xyz-hey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-hey-api-openapi.yml
- filename: heyresearch-xyz-market-api-openapi.yml
  format: yaml
  label: HEY Research Lab Market API
  slug: heyresearch-xyz-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-market-api-openapi.yml
- filename: heyresearch-xyz-partners-api-openapi.yml
  format: yaml
  label: HEY Research Lab Partners API
  slug: heyresearch-xyz-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-partners-api-openapi.yml
- filename: heyresearch-xyz-projects-api-openapi.yml
  format: yaml
  label: HEY Research Lab Projects API
  slug: heyresearch-xyz-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-projects-api-openapi.yml
- filename: heyresearch-xyz-research-api-openapi.yml
  format: yaml
  label: HEY Research Lab Research API
  slug: heyresearch-xyz-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-research-api-openapi.yml
- filename: heyresearch-xyz-status-api-openapi.yml
  format: yaml
  label: HEY Research Lab Status API
  slug: heyresearch-xyz-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heyresearch.xyz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 13:40:15 2027 GMT
  host: heyresearch.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HEY Research Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HEY Research Lab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HEY Research Lab
provider_slug: heyresearch-xyz
slug: heyresearch-xyz-domain-security
source_filename: heyresearch-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heyresearch.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:40:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heyresearch.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heyresearch-xyz/security/heyresearch-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Data
- Decentralized Finance
- Community
---
