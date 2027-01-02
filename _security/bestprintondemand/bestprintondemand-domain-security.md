---
api_specs:
- filename: bestprintondemand-print-on-demand-costs-api-openapi.yml
  format: yaml
  label: BestPrintOnDemand API
  slug: bestprintondemand-print-on-demand-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestprintondemand/openapi/bestprintondemand-print-on-demand-costs-api-openapi.yml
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
  domain: bestprintondemand.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 20:57:25 2027 GMT
  host: bestprintondemand.co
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
name: BestPrintOnDemand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BestPrintOnDemand, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: BestPrintOnDemand
provider_slug: bestprintondemand
slug: bestprintondemand-domain-security
source_filename: bestprintondemand-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bestprintondemand.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 20:57:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bestprintondemand.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bestprintondemand/security/bestprintondemand-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Print on Demand
- Pricing
- OpenAPI
---
