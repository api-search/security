---
api_specs:
- filename: cardinal-gray-openapi-generated.yml
  format: yaml
  label: Cardinal Gray API
  slug: cardinal-gray-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardinal-gray/openapi/_ae-authored/cardinal-gray-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: cardinalgray.com
  spf: true
hosts:
- cert_expires: Feb 26 10:43:43 2027 GMT
  host: www.cardinalgray.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cardinal Gray Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cardinal Gray, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cardinal Gray
provider_slug: cardinal-gray
slug: cardinal-gray-domain-security
source_filename: cardinal-gray-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cardinalgray.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:43:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cardinalgray.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cardinal-gray/security/cardinal-gray-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Auto Loans
- Originations
- Servicing
- titling
- E-Signature
- lien release
---
