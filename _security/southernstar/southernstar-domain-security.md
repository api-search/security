---
description: ''
domains:
- caa:
  - 0 issue "godaddy.com"
  - 0 issue "starfieldtech.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: southernstar.com
  spf: true
hosts:
- cert_expires: Mar  4 03:26:31 2027 GMT
  host: southernstar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Southernstar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Southernstar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Southernstar
provider_slug: southernstar
slug: southernstar-domain-security
source_filename: southernstar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: southernstar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:26:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: southernstar.com\n  dnssec: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/southernstar/security/southernstar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Infrastructure
- Natural Gas
- Safety
- Sustainability
- Company
---
