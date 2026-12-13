---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: intellispark.com
  spf: true
hosts:
- cert_expires: Mar  1 15:50:31 2027 GMT
  host: intellispark.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Intellispark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intellispark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Intellispark
provider_slug: intellispark
slug: intellispark-domain-security
source_filename: intellispark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intellispark.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:50:31 2027 GMT\n  hsts: false\ndomains:\n- domain: intellispark.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intellispark/security/intellispark-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Software-as-a-Service
- Student Success
- K-12
- Platform
---
