---
api_specs:
- filename: superposition-api-openapi-generated.yml
  format: yaml
  label: Superposition API Reference Authenticate and integrate with the Superposition API. API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superposition/openapi/_ae-authored/superposition-api-openapi-generated.yml
- filename: superposition-core-openapi-generated.yml
  format: yaml
  label: Superposition core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superposition/openapi/_ae-authored/superposition-core-openapi-generated.yml
- filename: superposition-guides-openapi-generated.yml
  format: yaml
  label: Superposition Guides Set up your workspace, create a role, and run your first search. API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superposition/openapi/_ae-authored/superposition-guides-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superposition.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb 10 15:08:48 2027 GMT
  host: superposition.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 15:08:48 2027 GMT
  host: docs.superposition.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 15:08:48 2027 GMT
  host: app.superposition.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Superposition Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superposition, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Superposition
provider_slug: superposition
slug: superposition-domain-security
source_filename: superposition-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superposition.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:08:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.superposition.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:08:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.superposition.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:08:48 2027 GMT\n  hsts: null\ndomains:\n- domain: superposition.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superposition/security/superposition-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Recruiting
- Startups
- Talent
- Hiring
---
