---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mediwhale.com
  spf: true
hosts:
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: mediwhale.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mediwhale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mediwhale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mediwhale
provider_slug: mediwhale
slug: mediwhale-domain-security
source_filename: mediwhale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mediwhale.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mediwhale.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mediwhale/security/mediwhale-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Cardiology
- Diagnostics
- Medical Imaging
---
