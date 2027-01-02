---
api_specs:
- filename: leadfuze-email-verification-api-openapi.yml
  format: yaml
  label: LeadFuze Email verification API
  slug: leadfuze-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-email-verification-api-openapi.yml
- filename: leadfuze-enrichment-api-openapi.yml
  format: yaml
  label: LeadFuze Enrichment API
  slug: leadfuze-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-enrichment-api-openapi.yml
- filename: leadfuze-identity-resolution-pixel-api-openapi.yml
  format: yaml
  label: LeadFuze Identity Resolution Pixel API
  slug: leadfuze-identity-resolution-pixel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-identity-resolution-pixel-api-openapi.yml
- filename: leadfuze-integrations-api-openapi.yml
  format: yaml
  label: LeadFuze Integrations API
  slug: leadfuze-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-integrations-api-openapi.yml
- filename: leadfuze-intent-data-api-openapi.yml
  format: yaml
  label: LeadFuze Intent data API
  slug: leadfuze-intent-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-intent-data-api-openapi.yml
- filename: leadfuze-lead-database-api-openapi.yml
  format: yaml
  label: LeadFuze Lead database API
  slug: leadfuze-lead-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-lead-database-api-openapi.yml
- filename: leadfuze-phone-validation-api-openapi.yml
  format: yaml
  label: LeadFuze Phone validation API
  slug: leadfuze-phone-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfuze/openapi/leadfuze-phone-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leadfuze.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Mar  4 23:16:16 2027 GMT
  host: leadfuze.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:16:16 2027 GMT
  host: www.leadfuze.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 04:52:04 2027 GMT
  host: console.leadfuze.com
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LeadFuze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeadFuze, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LeadFuze
provider_slug: leadfuze
slug: leadfuze-domain-security
source_filename: leadfuze-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadfuze.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:16:16 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.leadfuze.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:16:16 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: console.leadfuze.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:52:04 2027 GMT\n  hsts: false\ndomains:\n- domain: leadfuze.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leadfuze/security/leadfuze-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lead Generation
- Sales
- Marketing
- Data Enrichment
- B2B
---
