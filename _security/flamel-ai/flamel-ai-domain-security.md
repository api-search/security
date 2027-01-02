---
api_specs:
- filename: flamel-ai-flamel-content-tools-api-openapi.yml
  format: yaml
  label: Flamel.ai Flamel content tools API
  slug: flamel-ai-flamel-content-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flamel-ai/openapi/flamel-ai-flamel-content-tools-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.flamel.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: flamel.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 07:22:38 2027 GMT
  host: flamel.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 06:59:50 2027 GMT
  host: www.flamel.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flamel.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flamel.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Flamel.ai
provider_slug: flamel-ai
slug: flamel-ai-domain-security
source_filename: flamel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flamel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:22:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.flamel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 06:59:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flamel.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.flamel.ai\n      alpn:\n  \
  \    - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/flamel-ai/security/flamel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Marketing
- Franchise
- Multi-Location
- Content
- Engagement
---
