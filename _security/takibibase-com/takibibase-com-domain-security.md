---
api_specs:
- filename: takibibase-com-ask-api-openapi.yml
  format: yaml
  label: Takibi Base Ask API
  slug: takibibase-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takibibase-com/openapi/takibibase-com-ask-api-openapi.yml
- filename: takibibase-com-documents-api-openapi.yml
  format: yaml
  label: Takibi Base Documents API
  slug: takibibase-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takibibase-com/openapi/takibibase-com-documents-api-openapi.yml
- filename: takibibase-com-notes-api-openapi.yml
  format: yaml
  label: Takibi Base Notes API
  slug: takibibase-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takibibase-com/openapi/takibibase-com-notes-api-openapi.yml
- filename: takibibase-com-projects-api-openapi.yml
  format: yaml
  label: Takibi Base Projects API
  slug: takibibase-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takibibase-com/openapi/takibibase-com-projects-api-openapi.yml
- filename: takibibase-com-search-api-openapi.yml
  format: yaml
  label: Takibi Base Search API
  slug: takibibase-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takibibase-com/openapi/takibibase-com-search-api-openapi.yml
- filename: takibibase-com-tasks-api-openapi.yml
  format: yaml
  label: Takibi Base Tasks API
  slug: takibibase-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takibibase-com/openapi/takibibase-com-tasks-api-openapi.yml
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
  domain: takibibase.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 09:02:07 2027 GMT
  host: takibibase.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 13:05:40 2027 GMT
  host: app.takibibase.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Takibi Base Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Takibi Base, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Takibi Base
provider_slug: takibibase-com
slug: takibibase-com-domain-security
source_filename: takibibase-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: takibibase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:02:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.takibibase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:05:40 2027 GMT\n  hsts: false\ndomains:\n- domain: takibibase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/takibibase-com/security/takibibase-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Solo Professionals
- Productivity
---
