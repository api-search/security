---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: iqvia.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: appatureinc.com
  spf: true
hosts:
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: www.iqvia.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
- host: api.appatureinc.com
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: IQVIA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IQVIA, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IQVIA
provider_slug: iqvia
slug: iqvia-domain-security
source_filename: iqvia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iqvia.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.appatureinc.com\n  https: false\ndomains:\n- domain: iqvia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: appatureinc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iqvia/security/iqvia-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Analytics
- Clinical Research
- Fortune 500
- Healthcare
- Life Sciences
- Clinical Trials
- Pharmaceuticals
- Biotechnology
---
