---
api_specs:
- filename: soda-health-docs-api-openapi.yml
  format: yaml
  label: Soda Health Docs API
  slug: soda-health-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-health/openapi/soda-health-docs-api-openapi.yml
- filename: soda-health-docs-auth-api-openapi.yml
  format: yaml
  label: Soda Health Docs Auth API
  slug: soda-health-docs-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-health/openapi/soda-health-docs-auth-api-openapi.yml
- filename: soda-health-evermore-docs-portal-api-openapi.yml
  format: yaml
  label: Soda Health Evermore Docs Portal API
  slug: soda-health-evermore-docs-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-health/openapi/soda-health-evermore-docs-portal-api-openapi.yml
- filename: soda-health-health-api-openapi.yml
  format: yaml
  label: Soda Health API
  slug: soda-health-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-health/openapi/soda-health-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: evermoreoutcomes.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - microsoft
hosts:
- cert_expires: Mar  8 00:42:05 2027 GMT
  host: docs.evermoreoutcomes.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Soda Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soda Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Soda Health
provider_slug: soda-health
slug: soda-health-domain-security
source_filename: soda-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.evermoreoutcomes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:42:05 2027 GMT\n  hsts: null\ndomains:\n- domain: evermoreoutcomes.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soda-health/security/soda-health-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Health Benefits
- Medicare Advantage
- Medicaid
- Supplemental Benefits
- Benefits Administration
- Documentation Portal
---
