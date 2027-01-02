---
api_specs:
- filename: autokitteh-openapi-generated.yml
  format: yaml
  label: AutoKitteh API
  slug: autokitteh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autokitteh/openapi/_ae-authored/autokitteh-openapi-generated.yml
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
  domain: autokitteh.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 20 23:39:28 2027 GMT
  host: autokitteh.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 02:43:43 2027 GMT
  host: docs.autokitteh.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AutoKitteh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoKitteh, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AutoKitteh
provider_slug: autokitteh
slug: autokitteh-domain-security
source_filename: autokitteh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autokitteh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:39:28 2027 GMT\n  hsts: null\n- host: docs.autokitteh.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 02:43:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autokitteh.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - hubspot\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autokitteh/security/autokitteh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Automation
- Orchestration
- Open Source
- Developer Tools
- Workflow Engine
---
