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
  domain: eltropy.com
  spf: true
hosts:
- cert_expires: Jan 11 18:54:43 2027 GMT
  host: eltropy.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eltropy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eltropy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eltropy
provider_slug: eltropy
slug: eltropy-domain-security
source_filename: eltropy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eltropy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 18:54:43 2027 GMT\n  hsts: null\ndomains:\n- domain: eltropy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eltropy/security/eltropy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Credit Union
- Community Banks
- Contact Center
- Lending
- Payments
- Fraud Prevention
- Branch Operations
---
