---
api_specs:
- filename: schoolchoicecompass-com-dataset-json-api-openapi.yml
  format: yaml
  label: School Choice Compass Dataset.json API
  slug: schoolchoicecompass-com-dataset-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-dataset-json-api-openapi.yml
- filename: schoolchoicecompass-com-federal-credit-json-api-openapi.yml
  format: yaml
  label: School Choice Compass Federal Credit.json API
  slug: schoolchoicecompass-com-federal-credit-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-federal-credit-json-api-openapi.yml
- filename: schoolchoicecompass-com-jurisdictions-api-openapi.yml
  format: yaml
  label: School Choice Compass Jurisdictions API
  slug: schoolchoicecompass-com-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-jurisdictions-api-openapi.yml
- filename: schoolchoicecompass-com-jurisdictions-json-api-openapi.yml
  format: yaml
  label: School Choice Compass Jurisdictions.json API
  slug: schoolchoicecompass-com-jurisdictions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolchoicecompass-com/openapi/schoolchoicecompass-com-jurisdictions-json-api-openapi.yml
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
  domain: schoolchoicecompass.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 15:27:52 2027 GMT
  host: schoolchoicecompass.com
  hsts: false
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
name: School Choice Compass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for School Choice Compass, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: School Choice Compass
provider_slug: schoolchoicecompass-com
slug: schoolchoicecompass-com-domain-security
source_filename: schoolchoicecompass-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schoolchoicecompass.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:27:52 2027 GMT\n  hsts: false\ndomains:\n- domain: schoolchoicecompass.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schoolchoicecompass-com/security/schoolchoicecompass-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Data
- Open Data
- School Choice
---
