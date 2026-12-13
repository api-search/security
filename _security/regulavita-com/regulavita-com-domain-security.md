---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: regulavita.com
  spf: true
hosts:
- cert_expires: Dec 26 20:48:15 2026 GMT
  host: regulavita.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RegulaVita Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RegulaVita, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RegulaVita
provider_slug: regulavita-com
slug: regulavita-com-domain-security
source_filename: regulavita-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: regulavita.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 20:48:15 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: regulavita.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regulavita-com/security/regulavita-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Drug Safety
- Regulatory
- Healthcare
- Automation
---
