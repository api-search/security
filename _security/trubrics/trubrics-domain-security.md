---
api_specs:
- filename: trubrics-events-api-openapi.yml
  format: yaml
  label: Trubrics Events API
  slug: trubrics-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trubrics/openapi/trubrics-events-api-openapi.yml
- filename: trubrics-llm-events-api-openapi.yml
  format: yaml
  label: Trubrics LLM Events API
  slug: trubrics-llm-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trubrics/openapi/trubrics-llm-events-api-openapi.yml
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
  domain: trubrics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 17:26:07 2027 GMT
  host: www.trubrics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 20:01:16 2027 GMT
  host: docs.trubrics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.trubrics.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trubrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trubrics, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trubrics
provider_slug: trubrics
slug: trubrics-domain-security
source_filename: trubrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trubrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:26:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.trubrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:01:16 2027 GMT\n  hsts: null\n- host: app.trubrics.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: trubrics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trubrics/security/trubrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Product Analytics
- Event Tracking
- Feedback
---
