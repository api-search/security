---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: honeynaps.com
  spf: true
hosts:
- cert_expires: Jan 11 17:40:04 2027 GMT
  host: www.honeynaps.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HoneyNaps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HoneyNaps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HoneyNaps
provider_slug: honeynaps
slug: honeynaps-domain-security
source_filename: honeynaps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.honeynaps.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 17:40:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: honeynaps.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/honeynaps/security/honeynaps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Health
- Artificial Intelligence
- Sleep Diagnostics
- Bio-signal Monitoring
- South Korea
---
