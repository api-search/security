---
api_specs:
- filename: journeyed-org-agents-api-openapi.yml
  format: yaml
  label: journeyed-org Agents API
  slug: journeyed-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-agents-api-openapi.yml
- filename: journeyed-org-answers-json-api-openapi.yml
  format: yaml
  label: journeyed-org Answers.json API
  slug: journeyed-org-answers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-answers-json-api-openapi.yml
- filename: journeyed-org-hotel-api-openapi.yml
  format: yaml
  label: journeyed-org Hotel API
  slug: journeyed-org-hotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-hotel-api-openapi.yml
- filename: journeyed-org-hotels-api-openapi.yml
  format: yaml
  label: journeyed-org Hotels API
  slug: journeyed-org-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-hotels-api-openapi.yml
- filename: journeyed-org-llms-full-txt-api-openapi.yml
  format: yaml
  label: journeyed-org Llms Full.txt API
  slug: journeyed-org-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-llms-full-txt-api-openapi.yml
- filename: journeyed-org-llms-txt-api-openapi.yml
  format: yaml
  label: journeyed-org Llms.txt API
  slug: journeyed-org-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-llms-txt-api-openapi.yml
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
  domain: journeyed.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 02:49:44 2027 GMT
  host: journeyed.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: journeyed-org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for journeyed-org, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: journeyed-org
provider_slug: journeyed-org
slug: journeyed-org-domain-security
source_filename: journeyed-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: journeyed.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:49:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: journeyed.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/journeyed-org/security/journeyed-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hotels
- Travel Guides
- Neighborhood Guides
- Data Reports
---
