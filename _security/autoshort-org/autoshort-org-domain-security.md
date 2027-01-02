---
api_specs:
- filename: autoshort-org-account-api-openapi.yml
  format: yaml
  label: AutoShort Account API
  slug: autoshort-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-account-api-openapi.yml
- filename: autoshort-org-catalog-api-openapi.yml
  format: yaml
  label: AutoShort Catalog API
  slug: autoshort-org-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-catalog-api-openapi.yml
- filename: autoshort-org-drafts-api-openapi.yml
  format: yaml
  label: AutoShort Drafts API
  slug: autoshort-org-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-drafts-api-openapi.yml
- filename: autoshort-org-motion-api-openapi.yml
  format: yaml
  label: AutoShort Motion API
  slug: autoshort-org-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-motion-api-openapi.yml
- filename: autoshort-org-pay-per-call-x402-api-openapi.yml
  format: yaml
  label: AutoShort Pay per call (x402) API
  slug: autoshort-org-pay-per-call-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-pay-per-call-x402-api-openapi.yml
- filename: autoshort-org-series-api-openapi.yml
  format: yaml
  label: AutoShort Series API
  slug: autoshort-org-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-series-api-openapi.yml
- filename: autoshort-org-videos-api-openapi.yml
  format: yaml
  label: AutoShort Videos API
  slug: autoshort-org-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-videos-api-openapi.yml
- filename: autoshort-org-webhooks-api-openapi.yml
  format: yaml
  label: AutoShort Webhooks API
  slug: autoshort-org-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoshort-org/openapi/autoshort-org-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autoshort.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 16 21:06:45 2027 GMT
  host: autoshort.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AutoShort Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoShort, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AutoShort
provider_slug: autoshort-org
slug: autoshort-org-domain-security
source_filename: autoshort-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autoshort.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:06:45 2027 GMT\n  hsts: false\ndomains:\n- domain: autoshort.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autoshort-org/security/autoshort-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Video Generation
- YouTube Shorts
- Automation
- Faceless Content
---
