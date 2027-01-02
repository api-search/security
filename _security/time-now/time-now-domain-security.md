---
api_specs:
- filename: time-now-developer-api-openapi.yml
  format: yaml
  label: Time.now Developer API
  slug: time-now-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/time-now/openapi/time-now-developer-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: time.now
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 16 18:39:32 2027 GMT
  host: time.now
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Time.now Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Time.now, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Time.now
provider_slug: time-now
slug: time-now-domain-security
source_filename: time-now-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: time.now\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:39:32 2027 GMT\n  hsts: false\ndomains:\n- domain: time.now\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/time-now/security/time-now-domain-security.yml
summary_line: TLSv1.3
tags:
- World Time API
- Developer Tools
- IoT
- Web Applications
- Timezone
- Geolocation
---
