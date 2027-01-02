---
api_specs:
- filename: newcastle-digitised-objects-api-openapi.yml
  format: yaml
  label: Digitised Objects Repository Search and Data API
  slug: digitised-objects
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-digitised-objects-api-openapi.yml
- filename: newcastle-entity-api-openapi.yml
  format: yaml
  label: Urban Observatory API (Urban Sciences Building) — Entity
  slug: urban-observatory-entity
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-entity-api-openapi.yml
- filename: newcastle-feed-api-openapi.yml
  format: yaml
  label: Urban Observatory API (Urban Sciences Building) — Feed
  slug: urban-observatory-feed
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-feed-api-openapi.yml
- filename: newcastle-summary-api-openapi.yml
  format: yaml
  label: Urban Observatory API (Urban Sciences Building) — Summary
  slug: urban-observatory-summary
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-summary-api-openapi.yml
- filename: newcastle-api-metadata-information-api-openapi.yml
  format: yaml
  label: Newcastle University API Metadata Information API
  slug: newcastle-api-metadata-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-api-metadata-information-api-openapi.yml
- filename: newcastle-collections-api-openapi.yml
  format: yaml
  label: Newcastle University Collections API
  slug: newcastle-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-collections-api-openapi.yml
- filename: newcastle-contentdm-api-openapi.yml
  format: yaml
  label: Newcastle University CONTEN Tdm API
  slug: newcastle-contentdm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-contentdm-api-openapi.yml
- filename: newcastle-items-api-openapi.yml
  format: yaml
  label: Newcastle University Items API
  slug: newcastle-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-items-api-openapi.yml
- filename: newcastle-tei-api-openapi.yml
  format: yaml
  label: Newcastle University TEI API
  slug: newcastle-tei-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-tei-api-openapi.yml
- filename: newcastle-time-series-api-openapi.yml
  format: yaml
  label: Newcastle University Time Series API
  slug: newcastle-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle/openapi/newcastle-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ncl.ac.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: www.ncl.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  6 11:10:32 2027 GMT
  host: api-dor.ncl.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: ecppec.ncl.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Newcastle University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Newcastle University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Newcastle University
provider_slug: newcastle
slug: newcastle-domain-security
source_filename: newcastle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ncl.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-dor.ncl.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:10:32 2027 GMT\n  hsts: false\n- host: ecppec.ncl.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ncl.ac.uk\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newcastle/security/newcastle-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Research Data
- Open Data
- Digital Library
- Identity Federation
- Smart Cities
- Cultural Heritage
---
