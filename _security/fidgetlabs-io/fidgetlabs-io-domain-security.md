---
api_specs:
- filename: fidgetlabs-io-ask-api-openapi.yml
  format: yaml
  label: Fidget Labs Ask API
  slug: fidgetlabs-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-ask-api-openapi.yml
- filename: fidgetlabs-io-eu-ai-act-api-openapi.yml
  format: yaml
  label: Fidget Labs EU AI Act API
  slug: fidgetlabs-io-eu-ai-act-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-eu-ai-act-api-openapi.yml
- filename: fidgetlabs-io-jobs-api-openapi.yml
  format: yaml
  label: Fidget Labs Jobs API
  slug: fidgetlabs-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-jobs-api-openapi.yml
- filename: fidgetlabs-io-offers-api-openapi.yml
  format: yaml
  label: Fidget Labs Offers API
  slug: fidgetlabs-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-offers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fidgetlabs.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 10 09:44:06 2027 GMT
  host: fidgetlabs.io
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
name: Fidget Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fidget Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fidget Labs
provider_slug: fidgetlabs-io
slug: fidgetlabs-io-domain-security
source_filename: fidgetlabs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fidgetlabs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:44:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fidgetlabs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fidgetlabs-io/security/fidgetlabs-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consulting
- Systems Integrator
- Artificial Intelligence
- EU AI Act
- MCP
- Compliance
- Digital Transformation
---
