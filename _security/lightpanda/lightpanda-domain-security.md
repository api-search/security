---
api_specs:
- filename: lightpanda-openapi.yml
  format: yaml
  label: Lightpanda CDP WebSocket Interface
  slug: lightpanda-cdp-websocket-interface
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightpanda/openapi/_original/lightpanda-openapi.yml
- filename: lightpanda-asyncapi.yml
  format: yaml
  label: Lightpanda Cloud
  slug: lightpanda-cloud
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/lightpanda/asyncapi/lightpanda-asyncapi.yml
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
  domain: lightpanda.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 01:54:25 2027 GMT
  host: lightpanda.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
- cert_expires: Feb  8 01:25:03 2027 GMT
  host: cloud.lightpanda.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lightpanda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightpanda, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Lightpanda
provider_slug: lightpanda
slug: lightpanda-domain-security
source_filename: lightpanda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightpanda.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:54:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\n- host: cloud.lightpanda.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:25:03 2027 GMT\n  hsts: null\ndomains:\n- domain: lightpanda.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightpanda/security/lightpanda-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Browser Automation
- WebSocket
- AI Agents
- Web Scraping
- Real-Time
- Chrome DevTools Protocol
---
