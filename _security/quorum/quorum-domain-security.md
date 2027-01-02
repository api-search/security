---
api_specs:
- filename: quorum-leases-api-openapi.yml
  format: yaml
  label: Quorum Software Leases API
  slug: quorum-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum/openapi/quorum-leases-api-openapi.yml
- filename: quorum-owners-api-openapi.yml
  format: yaml
  label: Quorum Software Owners API
  slug: quorum-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum/openapi/quorum-owners-api-openapi.yml
- filename: quorum-tracts-api-openapi.yml
  format: yaml
  label: Quorum Software Tracts API
  slug: quorum-tracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum/openapi/quorum-tracts-api-openapi.yml
- filename: quorum-wells-api-openapi.yml
  format: yaml
  label: Quorum Software Wells API
  slug: quorum-wells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum/openapi/quorum-wells-api-openapi.yml
- filename: quorum-division-orders-api-openapi.yml
  format: yaml
  label: Quorum Software Division Orders API
  slug: quorum-division-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum/openapi/quorum-division-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quorumsoftware.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 25 08:10:30 2027 GMT
  host: www.quorumsoftware.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.quorumsoftware.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quorum Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quorum Software, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quorum Software
provider_slug: quorum
slug: quorum-domain-security
source_filename: quorum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quorumsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:10:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.quorumsoftware.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: quorumsoftware.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quorum/security/quorum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Oil and Gas
- Upstream
- Land Management
- Royalty Accounting
- Production Reporting
---
