---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: corahealth.app
  spf: false
hosts:
- cert_expires: Feb  7 16:09:35 2027 GMT
  host: www.corahealth.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Cora
provider_slug: corahealth-app
slug: corahealth-app-domain-security
source_filename: corahealth-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.corahealth.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:09:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: corahealth.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corahealth-app/security/corahealth-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Fitness
- Coaching
- Wearables
- Personalization
---
