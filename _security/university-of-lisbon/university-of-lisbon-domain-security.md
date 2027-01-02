---
api_specs:
- filename: university-of-lisbon-campus-life-api-openapi.yml
  format: yaml
  label: University of Lisbon Campus Life API
  slug: university-of-lisbon-campus-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-campus-life-api-openapi.yml
- filename: university-of-lisbon-courses-api-openapi.yml
  format: yaml
  label: University of Lisbon Courses API
  slug: university-of-lisbon-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-courses-api-openapi.yml
- filename: university-of-lisbon-degrees-api-openapi.yml
  format: yaml
  label: University of Lisbon Degrees API
  slug: university-of-lisbon-degrees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-degrees-api-openapi.yml
- filename: university-of-lisbon-domain-model-api-openapi.yml
  format: yaml
  label: University of Lisbon Domain Model API
  slug: university-of-lisbon-domain-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-domain-model-api-openapi.yml
- filename: university-of-lisbon-institution-api-openapi.yml
  format: yaml
  label: University of Lisbon Institution API
  slug: university-of-lisbon-institution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-institution-api-openapi.yml
- filename: university-of-lisbon-person-api-openapi.yml
  format: yaml
  label: University of Lisbon Person API
  slug: university-of-lisbon-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-person-api-openapi.yml
- filename: university-of-lisbon-spaces-api-openapi.yml
  format: yaml
  label: University of Lisbon Spaces API
  slug: university-of-lisbon-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lisbon/openapi/university-of-lisbon-spaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ulisboa.pt
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 19 23:22:40 2027 GMT
  host: www.ulisboa.pt
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 17:17:00 2027 GMT
  host: repositorio.ulisboa.pt
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 23:17:46 2027 GMT
  host: catalogo-bibliotecas.ulisboa.pt
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Lisbon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Lisbon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: University of Lisbon
provider_slug: university-of-lisbon
slug: university-of-lisbon-domain-security
source_filename: university-of-lisbon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ulisboa.pt\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:22:40 2027 GMT\n  hsts: false\n- host: repositorio.ulisboa.pt\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 17:17:00 2027 GMT\n  hsts: null\n- host: catalogo-bibliotecas.ulisboa.pt\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 20 23:17:46 2027 GMT\n  hsts: false\ndomains:\n- domain: ulisboa.pt\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-lisbon/security/university-of-lisbon-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Portugal
- Europe
- Public Research University
- Course Catalog
- Research Repository
- Library
- Identity Federation
- OAI-PMH
- Open Access
- Erasmus Without Paper
- Metadata
---
