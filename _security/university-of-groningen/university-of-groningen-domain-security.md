---
api_specs:
- filename: university-of-groningen-academic-years-api-openapi.yml
  format: yaml
  label: University of Groningen Academic Years API
  slug: university-of-groningen-academic-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-academic-years-api-openapi.yml
- filename: university-of-groningen-courses-api-openapi.yml
  format: yaml
  label: University of Groningen Courses API
  slug: university-of-groningen-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-courses-api-openapi.yml
- filename: university-of-groningen-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Groningen OAI PMH API
  slug: university-of-groningen-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-oai-pmh-api-openapi.yml
- filename: university-of-groningen-option-lists-api-openapi.yml
  format: yaml
  label: University of Groningen Option Lists API
  slug: university-of-groningen-option-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-option-lists-api-openapi.yml
- filename: university-of-groningen-organization-api-openapi.yml
  format: yaml
  label: University of Groningen Organization API
  slug: university-of-groningen-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-organization-api-openapi.yml
- filename: university-of-groningen-programmes-api-openapi.yml
  format: yaml
  label: University of Groningen Programmes API
  slug: university-of-groningen-programmes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-programmes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: rug.nl
  spf: true
hosts:
- cert_expires: Jun 12 14:08:12 2027 GMT
  host: www.rug.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 12 10:24:40 2027 GMT
  host: signon.rug.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 20 05:03:21 2027 GMT
  host: pure.rug.nl
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Groningen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Groningen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Groningen
provider_slug: university-of-groningen
slug: university-of-groningen-domain-security
source_filename: university-of-groningen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rug.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 14:08:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: signon.rug.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 10:24:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pure.rug.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:03:21 2027 GMT\n  hsts: null\ndomains:\n- domain: rug.nl\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-groningen/security/university-of-groningen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Netherlands
- Europe
- Research
- Research Data
- Course Catalog
- Identity Federation
- OAI-PMH
- Library
- Metadata
- Open Data
---
