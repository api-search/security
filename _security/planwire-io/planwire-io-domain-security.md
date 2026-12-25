---
api_specs:
- filename: planwire-io-account-api-openapi.yml
  format: yaml
  label: PlanWire Account API
  slug: planwire-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-account-api-openapi.yml
- filename: planwire-io-applications-api-openapi.yml
  format: yaml
  label: PlanWire Applications API
  slug: planwire-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-applications-api-openapi.yml
- filename: planwire-io-councils-api-openapi.yml
  format: yaml
  label: PlanWire Councils API
  slug: planwire-io-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-councils-api-openapi.yml
- filename: planwire-io-system-api-openapi.yml
  format: yaml
  label: PlanWire System API
  slug: planwire-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-system-api-openapi.yml
- filename: planwire-io-webhooks-api-openapi.yml
  format: yaml
  label: PlanWire Webhooks API
  slug: planwire-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: planwire.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 21:12:22 2027 GMT
  host: planwire.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PlanWire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlanWire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PlanWire
provider_slug: planwire-io
slug: planwire-io-domain-security
source_filename: planwire-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: planwire.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 21:12:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: planwire.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/planwire-io/security/planwire-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Planning Data
- Property Data
- PropTech
- United Kingdom
- Local Government
- Webhooks
- Real Estate
---
