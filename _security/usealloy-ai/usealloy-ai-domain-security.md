---
api_specs:
- filename: usealloy-ai-openapi-generated.yml
  format: yaml
  label: Alloy Robotics API
  slug: usealloy-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usealloy-ai/openapi/_ae-authored/usealloy-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usealloy.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Mar  6 00:12:00 2027 GMT
  host: usealloy.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 03:30:06 2027 GMT
  host: docs.usealloy.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 13:26:07 2027 GMT
  host: aus.usealloy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alloy Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alloy Robotics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Alloy Robotics
provider_slug: usealloy-ai
slug: usealloy-ai-domain-security
source_filename: usealloy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usealloy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:12:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.usealloy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:30:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aus.usealloy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:26:07 2027 GMT\n  hsts: null\ndomains:\n- domain: usealloy.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usealloy-ai/security/usealloy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Robotics
- Platform
- Engineering
- Automation
---
