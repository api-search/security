---
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: dropsolid.com
  spf: true
hosts:
- cert_expires: Feb  6 11:59:15 2027 GMT
  host: dropsolid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dropsolid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dropsolid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dropsolid
provider_slug: dropsolid
slug: dropsolid-domain-security
source_filename: dropsolid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dropsolid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:59:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dropsolid.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dropsolid/security/dropsolid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital Experience Platform
- Drupal
- Marketing Automation
- Personalization
- MCP
- Hosting
---
