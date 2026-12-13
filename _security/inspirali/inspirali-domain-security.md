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
  domain: inspirali.com
  spf: true
hosts:
- cert_expires: May 10 17:32:22 2027 GMT
  host: www.inspirali.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Inspirali Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inspirali, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Inspirali
provider_slug: inspirali
slug: inspirali-domain-security
source_filename: inspirali-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inspirali.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 17:32:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inspirali.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inspirali/security/inspirali-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Healthcare
- Brazil
- Medical Education
- Platform
---
