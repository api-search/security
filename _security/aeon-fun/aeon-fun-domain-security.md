---
api_specs:
- filename: aeon-fun-api-openapi.json
  format: json
  label: aeon agent-facing API API
  slug: aeon-agent-facing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeon-fun/openapi/_original/aeon-fun-api-openapi.json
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
  domain: aeon.fun
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 05:05:10 2027 GMT
  host: aeon.fun
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 01:02:41 2027 GMT
  host: www.aeon.fun
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aeon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aeon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aeon
provider_slug: aeon-fun
slug: aeon-fun-domain-security
source_filename: aeon-fun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aeon.fun\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:05:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.aeon.fun\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 01:02:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aeon.fun\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aeon-fun/security/aeon-fun-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Open Source
- Framework
- Enterprise
---
