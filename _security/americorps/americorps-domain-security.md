---
api_specs:
- filename: americorps-catalog-api-openapi.yml
  format: yaml
  label: AmeriCorps Catalog API
  slug: americorps-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/americorps/openapi/americorps-catalog-api-openapi.yml
- filename: americorps-datasets-api-openapi.yml
  format: yaml
  label: AmeriCorps Datasets API
  slug: americorps-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/americorps/openapi/americorps-datasets-api-openapi.yml
- filename: americorps-metadata-api-openapi.yml
  format: yaml
  label: AmeriCorps Metadata API
  slug: americorps-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/americorps/openapi/americorps-metadata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: americorps.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: americorps.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 13:30:14 2027 GMT
  host: data.americorps.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AmeriCorps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AmeriCorps, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AmeriCorps
provider_slug: americorps
slug: americorps-domain-security
source_filename: americorps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: americorps.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\n- host: data.americorps.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 13:30:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: americorps.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/americorps/security/americorps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- National Service
- Volunteerism
- Community Development
- Civic Engagement
- Education
- Disaster Response
- Environmental Conservation
---
