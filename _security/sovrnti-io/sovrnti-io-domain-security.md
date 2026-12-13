---
api_specs:
- filename: sovrnti-io-builders-api-openapi.yml
  format: yaml
  label: Sovrnti Builders API
  slug: sovrnti-io-builders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-builders-api-openapi.yml
- filename: sovrnti-io-geographies-api-openapi.yml
  format: yaml
  label: Sovrnti Geographies API
  slug: sovrnti-io-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-geographies-api-openapi.yml
- filename: sovrnti-io-markets-api-openapi.yml
  format: yaml
  label: Sovrnti Markets API
  slug: sovrnti-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-markets-api-openapi.yml
- filename: sovrnti-io-products-api-openapi.yml
  format: yaml
  label: Sovrnti Products API
  slug: sovrnti-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-products-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@sovrnti.io"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: sovrnti.io
  spf: true
hosts:
- cert_expires: Feb 17 19:22:57 2027 GMT
  host: sovrnti.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sovrnti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sovrnti, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sovrnti
provider_slug: sovrnti-io
slug: sovrnti-io-domain-security
source_filename: sovrnti-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sovrnti.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:22:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: sovrnti.io\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@sovrnti.io\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sovrnti-io/security/sovrnti-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Sovereign
- Benchmarking
- Artificial Intelligence
- Decision Support
- Technology
---
