---
api_specs:
- filename: uc-davis-access-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — Access API
  slug: uc-davis-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-access-api-openapi.yml
- filename: uc-davis-documents-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — Documents API
  slug: uc-davis-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-documents-api-openapi.yml
- filename: uc-davis-equipment-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — Equipment API
  slug: uc-davis-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-equipment-api-openapi.yml
- filename: uc-davis-keys-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — Keys API
  slug: uc-davis-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-keys-api-openapi.yml
- filename: uc-davis-keyserials-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — KeySerials API
  slug: uc-davis-keyserials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-keyserials-api-openapi.yml
- filename: uc-davis-people-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — People API
  slug: uc-davis-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-people-api-openapi.yml
- filename: uc-davis-peopleadmin-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — PeopleAdmin API
  slug: uc-davis-peopleadmin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-peopleadmin-api-openapi.yml
- filename: uc-davis-spaces-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — Spaces API
  slug: uc-davis-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-spaces-api-openapi.yml
- filename: uc-davis-workstations-api-openapi.yml
  format: yaml
  label: PEAKS (CAES) — Workstations API
  slug: uc-davis-workstations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-workstations-api-openapi.yml
- filename: uc-davis-collection-api-openapi.yml
  format: yaml
  label: University of California, Davis Collection API
  slug: uc-davis-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-collection-api-openapi.yml
- filename: uc-davis-expert-api-openapi.yml
  format: yaml
  label: University of California, Davis Expert API
  slug: uc-davis-expert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-expert-api-openapi.yml
- filename: uc-davis-item-api-openapi.yml
  format: yaml
  label: University of California, Davis Item API
  slug: uc-davis-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-item-api-openapi.yml
- filename: uc-davis-page-search-api-openapi.yml
  format: yaml
  label: University of California, Davis page search API
  slug: uc-davis-page-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uc-davis/openapi/uc-davis-page-search-api-openapi.yml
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
  domain: ucdavis.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - docusign
  - google
  - openai
hosts:
- cert_expires: Mar  4 10:36:41 2027 GMT
  host: www.ucdavis.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: shibboleth.ucdavis.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: health.ucdavis.edu
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of California, Davis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of California, Davis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of California, Davis
provider_slug: uc-davis
slug: uc-davis-domain-security
source_filename: uc-davis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ucdavis.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:36:41 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: shibboleth.ucdavis.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: null\n- host: health.ucdavis.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\ndomains:\n- domain: ucdavis.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - docusign\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/uc-davis/security/uc-davis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United States
- California
- UC System
- Public Research University
- Research
- Research Data
- Identity Federation
- Digital Collections
- Library
- Health
- Open Source
---
