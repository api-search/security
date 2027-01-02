---
api_specs:
- filename: openclinica-authentication-api-openapi.yml
  format: yaml
  label: OpenClinica Authentication API
  slug: openclinica-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openclinica/openapi/openclinica-authentication-api-openapi.yml
- filename: openclinica-bulk-operations-api-openapi.yml
  format: yaml
  label: OpenClinica Bulk Operations API
  slug: openclinica-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openclinica/openapi/openclinica-bulk-operations-api-openapi.yml
- filename: openclinica-clinical-data-api-openapi.yml
  format: yaml
  label: OpenClinica Clinical Data API
  slug: openclinica-clinical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openclinica/openapi/openclinica-clinical-data-api-openapi.yml
- filename: openclinica-metadata-api-openapi.yml
  format: yaml
  label: OpenClinica Metadata API
  slug: openclinica-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openclinica/openapi/openclinica-metadata-api-openapi.yml
- filename: openclinica-participants-api-openapi.yml
  format: yaml
  label: OpenClinica Participants API
  slug: openclinica-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openclinica/openapi/openclinica-participants-api-openapi.yml
- filename: openclinica-study-events-api-openapi.yml
  format: yaml
  label: OpenClinica Study Events API
  slug: openclinica-study-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openclinica/openapi/openclinica-study-events-api-openapi.yml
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
  domain: openclinica.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 08:23:29 2027 GMT
  host: www.openclinica.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  1 09:14:34 2027 GMT
  host: docs.openclinica.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenClinica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenClinica, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenClinica
provider_slug: openclinica
slug: openclinica-domain-security
source_filename: openclinica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openclinica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:23:29 2027 GMT\n  hsts: false\n- host: docs.openclinica.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 09:14:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openclinica.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openclinica/security/openclinica-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Clinical Trials
- Electronic Data Capture
- EDC
- Clinical Data Management
- CDISC ODM
- Healthcare
- Open Source
---
