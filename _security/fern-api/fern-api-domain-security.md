---
api_specs:
- filename: fern-api-ask-api-openapi.yml
  format: yaml
  label: Fern Ask API
  slug: fern-api-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fern-api/openapi/fern-api-ask-api-openapi.yml
- filename: fern-api-website-sources-api-openapi.yml
  format: yaml
  label: Fern Website Sources API
  slug: fern-api-website-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fern-api/openapi/fern-api-website-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buildwithfern.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  2 18:58:31 2027 GMT
  host: buildwithfern.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan  7 05:14:10 2027 GMT
  host: fai.buildwithfern.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fern Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fern, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fern
provider_slug: fern-api
slug: fern-api-domain-security
source_filename: fern-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildwithfern.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 18:58:31 2027 GMT\n  hsts: null\n- host: fai.buildwithfern.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 05:14:10 2027 GMT\n  hsts: null\ndomains:\n- domain: buildwithfern.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fern-api/security/fern-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Lifecycle
- SDK Generation
- Client Library
- API Documentation
- Developer Tools
- OpenAPI
- CLI
- Open Source
- Developer Experience
- Documentation
---
