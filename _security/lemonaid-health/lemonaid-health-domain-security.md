---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lemonaidhealth.com
  spf: true
hosts:
- cert_expires: Mar  3 23:33:01 2027 GMT
  host: www.lemonaidhealth.com
  hsts: true
  hsts_max_age: 631138519
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lemonaid Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lemonaid Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lemonaid Health
provider_slug: lemonaid-health
slug: lemonaid-health-domain-security
source_filename: lemonaid-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lemonaidhealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:33:01 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\ndomains:\n- domain: lemonaidhealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lemonaid-health/security/lemonaid-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telehealth
- Healthcare
- Services
---
