---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - h2
      target: api.sprytools.com
    published: true
  dnssec: true
  domain: sprytools.com
  spf: true
hosts:
- cert_expires: Feb 23 03:00:17 2027 GMT
  host: sprytools.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpryTools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpryTools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SpryTools
provider_slug: sprytools-com
slug: sprytools-com-domain-security
source_filename: sprytools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sprytools.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 03:00:17 2027 GMT\n  hsts: false\ndomains:\n- domain: sprytools.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: api.sprytools.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sprytools-com/security/sprytools-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Utilities
- Developer Tools
- Design Tools
- Data Conversion
---
