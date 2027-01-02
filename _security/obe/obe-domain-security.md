---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: obefitness.com
  spf: true
hosts:
- cert_expires: Mar 16 21:48:49 2027 GMT
  host: obefitness.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Obé Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Obé, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Obé
provider_slug: obe
slug: obe-domain-security
source_filename: obe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obefitness.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 21:48:49 2027 GMT\n  hsts: null\ndomains:\n- domain: obefitness.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obe/security/obe-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Subscription
- Fitness Programs
- Corporate Wellness
---
