---
api_specs:
- filename: brandlive-brandlive-api-api-openapi.yml
  format: yaml
  label: Brandlive Brandlive API
  slug: brandlive-brandlive-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandlive/openapi/brandlive-brandlive-api-api-openapi.yml
- filename: brandlive-event-api-openapi.yml
  format: yaml
  label: Brandlive Event API
  slug: brandlive-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandlive/openapi/brandlive-event-api-openapi.yml
- filename: brandlive-registration-api-openapi.yml
  format: yaml
  label: Brandlive Registration API
  slug: brandlive-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandlive/openapi/brandlive-registration-api-openapi.yml
- filename: brandlive-registration-code-check-api-openapi.yml
  format: yaml
  label: Brandlive Registration Code Check API
  slug: brandlive-registration-code-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandlive/openapi/brandlive-registration-code-check-api-openapi.yml
- filename: brandlive-template-api-openapi.yml
  format: yaml
  label: Brandlive Template API
  slug: brandlive-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandlive/openapi/brandlive-template-api-openapi.yml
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
  domain: brandlive.com
  mta_sts: false
  mx: 9
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 27 03:47:27 2027 GMT
  host: www.brandlive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: api.brandlive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Brandlive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandlive, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brandlive
provider_slug: brandlive
slug: brandlive-domain-security
source_filename: brandlive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brandlive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:47:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.brandlive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: brandlive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 9\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandlive/security/brandlive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video
- Streaming
- Live Events
- Enterprise
---
