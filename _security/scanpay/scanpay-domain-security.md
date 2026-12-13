---
api_specs:
- filename: scanpay-openapi-generated.yml
  format: yaml
  label: Scanpay API
  slug: scanpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanpay/openapi/_ae-authored/scanpay-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:247@gjold.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: scanpay.dk
  spf: true
hosts:
- cert_expires: Feb 13 02:19:21 2027 GMT
  host: scanpay.dk
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scanpay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scanpay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Scanpay
provider_slug: scanpay
slug: scanpay-domain-security
source_filename: scanpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scanpay.dk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:19:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scanpay.dk\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:247@gjold.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scanpay/security/scanpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- PCI DSS
- Denmark
---
