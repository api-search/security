---
api_specs:
- filename: formlabs-consumables-api-openapi.yml
  format: yaml
  label: Formlabs Consumables API
  slug: formlabs-consumables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formlabs/openapi/formlabs-consumables-api-openapi.yml
- filename: formlabs-events-api-openapi.yml
  format: yaml
  label: Formlabs Events API
  slug: formlabs-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formlabs/openapi/formlabs-events-api-openapi.yml
- filename: formlabs-groups-api-openapi.yml
  format: yaml
  label: Formlabs Groups API
  slug: formlabs-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formlabs/openapi/formlabs-groups-api-openapi.yml
- filename: formlabs-printers-api-openapi.yml
  format: yaml
  label: Formlabs Printers API
  slug: formlabs-printers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formlabs/openapi/formlabs-printers-api-openapi.yml
- filename: formlabs-prints-api-openapi.yml
  format: yaml
  label: Formlabs Prints API
  slug: formlabs-prints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formlabs/openapi/formlabs-prints-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: formlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: formlabs.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: formlabs-dashboard-api-resources.s3.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.formlabs.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Formlabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formlabs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Formlabs
provider_slug: formlabs
slug: formlabs-domain-security
source_filename: formlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: formlabs-dashboard-api-resources.s3.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: null\n- host: api.formlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: formlabs.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formlabs/security/formlabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- 3D Printing
- SLA
- SLS
- Hardware
- Dashboards
---
