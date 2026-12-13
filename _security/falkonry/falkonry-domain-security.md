---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: falkonry.com
  spf: true
hosts:
- cert_expires: Jan  7 23:04:09 2027 GMT
  host: www.falkonry.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Falkonry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Falkonry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Falkonry
provider_slug: falkonry
slug: falkonry-domain-security
source_filename: falkonry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.falkonry.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:04:09 2027 GMT\n  hsts: false\ndomains:\n- domain: falkonry.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/falkonry/security/falkonry-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- TimeSeriesAI
- Analytics
- Anomaly Detection
- Industrial IoT
- ITObservability
---
