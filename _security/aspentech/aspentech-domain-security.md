---
api_specs:
- filename: aspentech-data-api-openapi.yml
  format: yaml
  label: AspenTech Data API
  slug: aspentech-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspentech/openapi/aspentech-data-api-openapi.yml
- filename: aspentech-historical-api-openapi.yml
  format: yaml
  label: AspenTech Historical API
  slug: aspentech-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspentech/openapi/aspentech-historical-api-openapi.yml
- filename: aspentech-items-api-openapi.yml
  format: yaml
  label: AspenTech Items API
  slug: aspentech-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspentech/openapi/aspentech-items-api-openapi.yml
- filename: aspentech-system-api-openapi.yml
  format: yaml
  label: AspenTech System API
  slug: aspentech-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspentech/openapi/aspentech-system-api-openapi.yml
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
  domain: aspentech.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 10:15:05 2027 GMT
  host: www.aspentech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 09:57:23 2027 GMT
  host: dev.knowledgecenter.aspentech.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.aspentech.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AspenTech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AspenTech, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AspenTech
provider_slug: aspentech
slug: aspentech-domain-security
source_filename: aspentech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aspentech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:15:05 2027 GMT\n  hsts: false\n- host: dev.knowledgecenter.aspentech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:57:23 2027 GMT\n  hsts: null\n- host: api.aspentech.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aspentech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aspentech/security/aspentech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Industrial IoT
- Process Optimization
- Manufacturing
- Energy
- Chemicals
- Time Series
---
