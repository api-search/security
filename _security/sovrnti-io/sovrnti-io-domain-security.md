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
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@sovrnti.io"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sovrnti.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Feb 17 19:22:57 2027 GMT
  host: sovrnti.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:29:58 2027 GMT
  host: docs.sovrnti.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 08:23:28 2027 GMT
  host: graph.sovrnti.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sovrnti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sovrnti, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sovrnti
provider_slug: sovrnti-io
slug: sovrnti-io-domain-security
source_filename: sovrnti-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sovrnti.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:22:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.sovrnti.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:29:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: graph.sovrnti.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:23:28 2027 GMT\n  hsts: null\ndomains:\n- domain: sovrnti.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@sovrnti.io\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sovrnti-io/security/sovrnti-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Sovereign
- Benchmarking
- Artificial Intelligence
- Decision Support
- Technology
---
