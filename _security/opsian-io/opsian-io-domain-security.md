---
api_specs:
- filename: opsian-io-company-api-openapi.yml
  format: yaml
  label: Opsian Company API
  slug: opsian-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsian-io/openapi/opsian-io-company-api-openapi.yml
- filename: opsian-io-enquiries-api-openapi.yml
  format: yaml
  label: Opsian Enquiries API
  slug: opsian-io-enquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsian-io/openapi/opsian-io-enquiries-api-openapi.yml
- filename: opsian-io-work-api-openapi.yml
  format: yaml
  label: Opsian Work API
  slug: opsian-io-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsian-io/openapi/opsian-io-work-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opsian.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 17:00:24 2027 GMT
  host: opsian.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Opsian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opsian, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Opsian
provider_slug: opsian-io
slug: opsian-io-domain-security
source_filename: opsian-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opsian.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:00:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: opsian.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opsian-io/security/opsian-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Custom Software
- Consulting
- Hospitality
- MCP
- OpenAPI
---
