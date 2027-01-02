---
api_specs:
- filename: gembook-xyz-assets-api-openapi.yml
  format: yaml
  label: Gembook Assets API
  slug: gembook-xyz-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-assets-api-openapi.yml
- filename: gembook-xyz-market-api-openapi.yml
  format: yaml
  label: Gembook Market API
  slug: gembook-xyz-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-market-api-openapi.yml
- filename: gembook-xyz-meta-api-openapi.yml
  format: yaml
  label: Gembook Meta API
  slug: gembook-xyz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-meta-api-openapi.yml
- filename: gembook-xyz-sets-api-openapi.yml
  format: yaml
  label: Gembook Sets API
  slug: gembook-xyz-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-sets-api-openapi.yml
- filename: gembook-xyz-webhooks-api-openapi.yml
  format: yaml
  label: Gembook Webhooks API
  slug: gembook-xyz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-webhooks-api-openapi.yml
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
  domain: gembook.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 03:12:16 2027 GMT
  host: gembook.xyz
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
name: Gembook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gembook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gembook
provider_slug: gembook-xyz
slug: gembook-xyz-domain-security
source_filename: gembook-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gembook.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:12:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gembook.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gembook-xyz/security/gembook-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pokemon
- Pricing
- Collectibles
- PSA
---
