---
description: ''
domains:
- caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "www.digicert.com"
  - 0 iodef "mailto:helpdesk@reveleer.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: reveleer.com
  spf: true
hosts:
- cert_expires: Jan 30 22:20:45 2027 GMT
  host: www.reveleer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reveleer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reveleer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Reveleer
provider_slug: health-data-vision
slug: health-data-vision-domain-security
source_filename: health-data-vision-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reveleer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:20:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reveleer.com\n  dnssec: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"www.digicert.com\"\n  - 0 iodef \"mailto:helpdesk@reveleer.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/health-data-vision/security/health-data-vision-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Value-Based Care
- Data Integration
- Platform
---
