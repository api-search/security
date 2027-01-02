---
api_specs:
- filename: tokenusage-dev-nerfwatch-api-openapi.yml
  format: yaml
  label: tokenusage-dev Nerfwatch API
  slug: tokenusage-dev-nerfwatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenusage-dev/openapi/tokenusage-dev-nerfwatch-api-openapi.yml
- filename: tokenusage-dev-resets-api-openapi.yml
  format: yaml
  label: tokenusage-dev Resets API
  slug: tokenusage-dev-resets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenusage-dev/openapi/tokenusage-dev-resets-api-openapi.yml
- filename: tokenusage-dev-resets-atom-api-openapi.yml
  format: yaml
  label: tokenusage-dev Resets.atom API
  slug: tokenusage-dev-resets-atom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenusage-dev/openapi/tokenusage-dev-resets-atom-api-openapi.yml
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
  domain: tokenusage.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 10:27:04 2027 GMT
  host: tokenusage.dev
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: tokenusage-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tokenusage-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: tokenusage-dev
provider_slug: tokenusage-dev
slug: tokenusage-dev-domain-security
source_filename: tokenusage-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokenusage.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:27:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: tokenusage.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokenusage-dev/security/tokenusage-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Token Usage
- Artificial Intelligence
- Analytics
- OpenAI
- Anthropic
---
