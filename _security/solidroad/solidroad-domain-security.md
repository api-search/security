---
api_specs:
- filename: solidroad-assignments-api-openapi.yml
  format: yaml
  label: Solidroad Assignments API
  slug: solidroad-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-assignments-api-openapi.yml
- filename: solidroad-attempts-api-openapi.yml
  format: yaml
  label: Solidroad Attempts API
  slug: solidroad-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-attempts-api-openapi.yml
- filename: solidroad-deletions-api-openapi.yml
  format: yaml
  label: Solidroad Deletions API
  slug: solidroad-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-deletions-api-openapi.yml
- filename: solidroad-enrollments-api-openapi.yml
  format: yaml
  label: Solidroad Enrollments API
  slug: solidroad-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-enrollments-api-openapi.yml
- filename: solidroad-groups-api-openapi.yml
  format: yaml
  label: Solidroad Groups API
  slug: solidroad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-groups-api-openapi.yml
- filename: solidroad-people-api-openapi.yml
  format: yaml
  label: Solidroad People API
  slug: solidroad-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-people-api-openapi.yml
- filename: solidroad-scorecards-api-openapi.yml
  format: yaml
  label: Solidroad Scorecards API
  slug: solidroad-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-scorecards-api-openapi.yml
- filename: solidroad-simulations-api-openapi.yml
  format: yaml
  label: Solidroad Simulations API
  slug: solidroad-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-simulations-api-openapi.yml
- filename: solidroad-whoami-api-openapi.yml
  format: yaml
  label: Solidroad Whoami API
  slug: solidroad-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-whoami-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: solidroad.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - notion
  - openai
hosts:
- cert_expires: Feb 12 09:35:25 2027 GMT
  host: solidroad.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Solidroad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solidroad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Solidroad
provider_slug: solidroad
slug: solidroad-domain-security
source_filename: solidroad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: solidroad.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:35:25 2027 GMT\n  hsts: false\ndomains:\n- domain: solidroad.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solidroad/security/solidroad-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Customer Experience
- Customer Service
- Training
- Learning and Development
- Simulation
- Coaching
---
