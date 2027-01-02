---
api_specs:
- filename: topalternatives-to-content-api-openapi.yml
  format: yaml
  label: TopAlternativesTo Content API
  slug: topalternatives-to-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topalternatives-to/openapi/topalternatives-to-content-api-openapi.yml
- filename: topalternatives-to-data-api-openapi.yml
  format: yaml
  label: TopAlternativesTo Data API
  slug: topalternatives-to-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topalternatives-to/openapi/topalternatives-to-data-api-openapi.yml
- filename: topalternatives-to-discovery-api-openapi.yml
  format: yaml
  label: TopAlternativesTo Discovery API
  slug: topalternatives-to-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topalternatives-to/openapi/topalternatives-to-discovery-api-openapi.yml
- filename: topalternatives-to-submissions-api-openapi.yml
  format: yaml
  label: TopAlternativesTo Submissions API
  slug: topalternatives-to-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topalternatives-to/openapi/topalternatives-to-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: topalternatives.to
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 18:32:27 2027 GMT
  host: topalternatives.to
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
name: TopAlternativesTo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TopAlternativesTo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TopAlternativesTo
provider_slug: topalternatives-to
slug: topalternatives-to-domain-security
source_filename: topalternatives-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: topalternatives.to\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:32:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: topalternatives.to\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/topalternatives-to/security/topalternatives-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software Comparison
- Alternatives
- Pricing
- OpenAPI
---
