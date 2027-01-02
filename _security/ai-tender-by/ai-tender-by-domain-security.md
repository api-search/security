---
api_specs:
- filename: ai-tender-by-counterparty-check-php-api-openapi.yml
  format: yaml
  label: AI-TENDER Counterparty Check.php API
  slug: ai-tender-by-counterparty-check-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-tender-by/openapi/ai-tender-by-counterparty-check-php-api-openapi.yml
- filename: ai-tender-by-public-api-openapi.yml
  format: yaml
  label: AI-TENDER Public API
  slug: ai-tender-by-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-tender-by/openapi/ai-tender-by-public-api-openapi.yml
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
  domain: ai-tender.by
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 15:03:26 2027 GMT
  host: ai-tender.by
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI-TENDER Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI-TENDER, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AI-TENDER
provider_slug: ai-tender-by
slug: ai-tender-by-domain-security
source_filename: ai-tender-by-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai-tender.by\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:03:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ai-tender.by\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-tender-by/security/ai-tender-by-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Tender
- Government Procurement
- Belarus
- Invitation-Only
---
