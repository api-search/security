---
api_specs:
- filename: renaissance-lexile-api-openapi.yml
  format: yaml
  label: Lexile API
  slug: lexile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-lexile-api-openapi.yml
- filename: renaissance-classes-api-openapi.yml
  format: yaml
  label: Renaissance Classes API
  slug: renaissance-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-classes-api-openapi.yml
- filename: renaissance-events-api-openapi.yml
  format: yaml
  label: Renaissance Events API
  slug: renaissance-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-events-api-openapi.yml
- filename: renaissance-health-api-openapi.yml
  format: yaml
  label: Renaissance Health API
  slug: renaissance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-health-api-openapi.yml
- filename: renaissance-pathway-api-openapi.yml
  format: yaml
  label: Renaissance Pathway API
  slug: renaissance-pathway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-pathway-api-openapi.yml
- filename: renaissance-predictions-api-openapi.yml
  format: yaml
  label: Renaissance Predictions API
  slug: renaissance-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-predictions-api-openapi.yml
- filename: renaissance-reading-level-api-openapi.yml
  format: yaml
  label: Renaissance Reading Level API
  slug: renaissance-reading-level-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-reading-level-api-openapi.yml
- filename: renaissance-skills-api-openapi.yml
  format: yaml
  label: Renaissance Skills API
  slug: renaissance-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-skills-api-openapi.yml
- filename: renaissance-utility-api-openapi.yml
  format: yaml
  label: Renaissance Utility API
  slug: renaissance-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-utility-api-openapi.yml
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
  domain: renaissance.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Feb 14 02:08:00 2027 GMT
  host: www.renaissance.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.proxile.renaissance.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: proficiency.renaissance.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Renaissance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Renaissance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Renaissance
provider_slug: renaissance
slug: renaissance-domain-security
source_filename: renaissance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.renaissance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:08:00 2027 GMT\n  hsts: false\n- host: api.proxile.renaissance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: proficiency.renaissance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: renaissance.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/renaissance/security/renaissance-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Education
- EdTech
- K-12
- Assessment
- Learning Analytics
- Student Data
- OneRoster
- LTI
- Ed-Fi
- Rostering
- Interoperability
- Machine Learning
---
