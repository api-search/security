---
api_specs:
- filename: opinly-ai-content-api-openapi.yml
  format: yaml
  label: Opinly Content API
  slug: opinly-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opinly-ai/openapi/opinly-ai-content-api-openapi.yml
- filename: opinly-ai-events-api-openapi.yml
  format: yaml
  label: Opinly Events API
  slug: opinly-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opinly-ai/openapi/opinly-ai-events-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opinly.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jul  1 10:25:09 2027 GMT
  host: opinly.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 17:38:55 2027 GMT
  host: sdk.opinly.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Opinly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opinly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Opinly
provider_slug: opinly-ai
slug: opinly-ai-domain-security
source_filename: opinly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opinly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 10:25:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sdk.opinly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 17:38:55 2027 GMT\n  hsts: false\ndomains:\n- domain: opinly.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opinly-ai/security/opinly-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SEO
- Artificial Intelligence
- Marketing
- Automation
---
