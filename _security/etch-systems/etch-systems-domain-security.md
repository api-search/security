---
api_specs:
- filename: etch-systems-auditor-api-openapi.yml
  format: yaml
  label: Etch Auditor API
  slug: etch-systems-auditor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-auditor-api-openapi.yml
- filename: etch-systems-discovery-api-openapi.yml
  format: yaml
  label: Etch Discovery API
  slug: etch-systems-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-discovery-api-openapi.yml
- filename: etch-systems-onboarding-api-openapi.yml
  format: yaml
  label: Etch Onboarding API
  slug: etch-systems-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-onboarding-api-openapi.yml
- filename: etch-systems-portable-identity-api-openapi.yml
  format: yaml
  label: Etch Portable identity API
  slug: etch-systems-portable-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etch-systems/openapi/etch-systems-portable-identity-api-openapi.yml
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
  domain: etch.systems
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 08:09:07 2027 GMT
  host: etch.systems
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
name: Etch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Etch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Etch
provider_slug: etch-systems
slug: etch-systems-domain-security
source_filename: etch-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: etch.systems\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:09:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: etch.systems\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/etch-systems/security/etch-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Security
- Auditing
- Blockchain
- Open Source
- Company
---
