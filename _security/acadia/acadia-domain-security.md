---
api_specs:
- filename: acadia-employees-api-openapi.yml
  format: yaml
  label: Acadia Employees API
  slug: acadia-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acadia/openapi/acadia-employees-api-openapi.yml
- filename: acadia-quizzes-api-openapi.yml
  format: yaml
  label: Acadia Quizzes API
  slug: acadia-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acadia/openapi/acadia-quizzes-api-openapi.yml
- filename: acadia-roles-api-openapi.yml
  format: yaml
  label: Acadia Roles API
  slug: acadia-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acadia/openapi/acadia-roles-api-openapi.yml
- filename: acadia-skills-api-openapi.yml
  format: yaml
  label: Acadia Skills API
  slug: acadia-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acadia/openapi/acadia-skills-api-openapi.yml
- filename: acadia-work-instructions-api-openapi.yml
  format: yaml
  label: Acadia Work Instructions API
  slug: acadia-work-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acadia/openapi/acadia-work-instructions-api-openapi.yml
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
  domain: acadia-software.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - slack
hosts:
- cert_expires: Feb 27 22:34:11 2027 GMT
  host: www.acadia-software.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.acadia-software.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Acadia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acadia, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Acadia
provider_slug: acadia
slug: acadia-domain-security
source_filename: acadia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acadia-software.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:34:11 2027 GMT\n  hsts: false\n- host: api.acadia-software.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: acadia-software.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acadia/security/acadia-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Connected Worker
- Knowledge Management
- Manufacturing
- Skills Management
- Training
- Workforce Development
---
