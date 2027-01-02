---
api_specs:
- filename: potarix-com-account-api-openapi.yml
  format: yaml
  label: Potarix Account API
  slug: potarix-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-account-api-openapi.yml
- filename: potarix-com-admin-api-openapi.yml
  format: yaml
  label: Potarix Admin API
  slug: potarix-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-admin-api-openapi.yml
- filename: potarix-com-billing-api-openapi.yml
  format: yaml
  label: Potarix Billing API
  slug: potarix-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-billing-api-openapi.yml
- filename: potarix-com-enrich-api-openapi.yml
  format: yaml
  label: Potarix Enrich API
  slug: potarix-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrich-api-openapi.yml
- filename: potarix-com-enrichment-api-openapi.yml
  format: yaml
  label: Potarix Enrichment API
  slug: potarix-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrichment-api-openapi.yml
- filename: potarix-com-health-api-openapi.yml
  format: yaml
  label: Potarix Health API
  slug: potarix-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-health-api-openapi.yml
- filename: potarix-com-ledger-api-openapi.yml
  format: yaml
  label: Potarix Ledger API
  slug: potarix-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-ledger-api-openapi.yml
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
  domain: potarix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 20:43:59 2027 GMT
  host: www.potarix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 08:26:45 2027 GMT
  host: enricher.potarix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:50:32 2027 GMT
  host: api.potarix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Potarix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Potarix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Potarix
provider_slug: potarix-com
slug: potarix-com-domain-security
source_filename: potarix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.potarix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:43:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: enricher.potarix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:26:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.potarix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:50:32 2027 GMT\n  hsts: null\ndomains:\n- domain: potarix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/potarix-com/security/potarix-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Startups
- Funding
- Research
---
