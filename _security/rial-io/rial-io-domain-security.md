---
api_specs:
- filename: rial-io-audits-api-openapi.yml
  format: yaml
  label: Rial Audits API
  slug: rial-io-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-audits-api-openapi.yml
- filename: rial-io-credits-api-openapi.yml
  format: yaml
  label: Rial Credits API
  slug: rial-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-credits-api-openapi.yml
- filename: rial-io-databases-api-openapi.yml
  format: yaml
  label: Rial Databases API
  slug: rial-io-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-databases-api-openapi.yml
- filename: rial-io-templates-api-openapi.yml
  format: yaml
  label: Rial Templates API
  slug: rial-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-templates-api-openapi.yml
- filename: rial-io-verifications-api-openapi.yml
  format: yaml
  label: Rial Verifications API
  slug: rial-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-verifications-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rial.io
  spf: true
hosts:
- cert_expires: Jan 18 18:21:00 2027 GMT
  host: rial.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rial, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rial
provider_slug: rial-io
slug: rial-io-domain-security
source_filename: rial-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rial.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 18:21:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rial.io\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rial-io/security/rial-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Photo Verification
- SDK
- AI Detection
- Security
- Company
---
