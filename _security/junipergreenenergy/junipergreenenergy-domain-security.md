---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: junipergreenenergy.com
  spf: true
hosts:
- cert_expires: Mar  3 17:15:03 2027 GMT
  host: junipergreenenergy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Junipergreenenergy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Junipergreenenergy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Junipergreenenergy
provider_slug: junipergreenenergy
slug: junipergreenenergy-domain-security
source_filename: junipergreenenergy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: junipergreenenergy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:15:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: junipergreenenergy.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/junipergreenenergy/security/junipergreenenergy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Renewable Energy
- Solar
- Wind
- Sustainability
---
