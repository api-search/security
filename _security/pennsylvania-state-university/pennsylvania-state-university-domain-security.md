---
api_specs:
- filename: pennsylvania-state-university-buildings-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Buildings API
  slug: pennsylvania-state-university-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-buildings-api-openapi.yml
- filename: pennsylvania-state-university-campuses-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Campuses API
  slug: pennsylvania-state-university-campuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-campuses-api-openapi.yml
- filename: pennsylvania-state-university-events-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Events API
  slug: pennsylvania-state-university-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-events-api-openapi.yml
- filename: pennsylvania-state-university-health-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Health API
  slug: pennsylvania-state-university-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-health-api-openapi.yml
- filename: pennsylvania-state-university-rooms-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Rooms API
  slug: pennsylvania-state-university-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-rooms-api-openapi.yml
- filename: pennsylvania-state-university-collections-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Collections API
  slug: pennsylvania-state-university-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-collections-api-openapi.yml
- filename: pennsylvania-state-university-dois-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Dois API
  slug: pennsylvania-state-university-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-dois-api-openapi.yml
- filename: pennsylvania-state-university-featured-resources-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Featured Resources API
  slug: pennsylvania-state-university-featured-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-featured-resources-api-openapi.yml
- filename: pennsylvania-state-university-files-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Files API
  slug: pennsylvania-state-university-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-files-api-openapi.yml
- filename: pennsylvania-state-university-ingest-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Ingest API
  slug: pennsylvania-state-university-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-ingest-api-openapi.yml
- filename: pennsylvania-state-university-organization-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Organization API
  slug: pennsylvania-state-university-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-organization-api-openapi.yml
- filename: pennsylvania-state-university-publication-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Publication API
  slug: pennsylvania-state-university-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-publication-api-openapi.yml
- filename: pennsylvania-state-university-uploads-api-openapi.yml
  format: yaml
  label: Pennsylvania State University Uploads API
  slug: pennsylvania-state-university-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-uploads-api-openapi.yml
- filename: pennsylvania-state-university-user-api-openapi.yml
  format: yaml
  label: Pennsylvania State University User API
  slug: pennsylvania-state-university-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennsylvania-state-university/openapi/pennsylvania-state-university-user-api-openapi.yml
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
  domain: psu.edu
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.psu.edu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: etda.libraries.psu.edu
  https: false
  https_record:
    present: false
- cert_expires: May  5 23:59:59 2027 GMT
  host: as1.fim.psu.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pennsylvania State University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pennsylvania State University, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pennsylvania State University
provider_slug: pennsylvania-state-university
slug: pennsylvania-state-university-domain-security
source_filename: pennsylvania-state-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.psu.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: etda.libraries.psu.edu\n  https_record:\n    present: false\n  https: false\n- host: as1.fim.psu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: psu.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/pennsylvania-state-university/security/pennsylvania-state-university-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Land Grant
- Big Ten
- Research
- Research Data
- Research Repository
- Open Access
- Identity Federation
- Library
- Facilities
- United States
---
