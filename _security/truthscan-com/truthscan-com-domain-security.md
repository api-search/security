---
api_specs:
- filename: truthscan-com-openapi-generated.yml
  format: yaml
  label: TruthScan API
  slug: truthscan-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthscan-com/openapi/_ae-authored/truthscan-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@truthscan.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: truthscan.com
  spf: true
hosts:
- cert_expires: Jan  4 08:29:37 2027 GMT
  host: truthscan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TruthScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TruthScan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TruthScan
provider_slug: truthscan-com
slug: truthscan-com-domain-security
source_filename: truthscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truthscan.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 08:29:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: truthscan.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@truthscan.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truthscan-com/security/truthscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Content Detection
- Fraud Prevention
- Image Detection
- PDF Detection
- KYC
- Insurance
- E-Commerce
- Marketplace
---
