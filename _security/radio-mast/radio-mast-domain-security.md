---
api_specs:
- filename: radio-mast-analytics-api-openapi.yml
  format: yaml
  label: Radio Mast Analytics API
  slug: radio-mast-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-mast/openapi/radio-mast-analytics-api-openapi.yml
- filename: radio-mast-listener-pools-api-openapi.yml
  format: yaml
  label: Radio Mast Listener Pools API
  slug: radio-mast-listener-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-mast/openapi/radio-mast-listener-pools-api-openapi.yml
- filename: radio-mast-radio-mast-api-api-openapi.yml
  format: yaml
  label: Radio Mast Radio Mast API
  slug: radio-mast-radio-mast-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-mast/openapi/radio-mast-radio-mast-api-api-openapi.yml
- filename: radio-mast-radio-stations-api-openapi.yml
  format: yaml
  label: Radio Mast Radio Stations API
  slug: radio-mast-radio-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-mast/openapi/radio-mast-radio-stations-api-openapi.yml
- filename: radio-mast-radio-streams-api-openapi.yml
  format: yaml
  label: Radio Mast Radio Streams API
  slug: radio-mast-radio-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radio-mast/openapi/radio-mast-radio-streams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: radiomast.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 02:24:37 2027 GMT
  host: radiomast.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 12 02:24:37 2027 GMT
  host: www.radiomast.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  8 22:51:51 2027 GMT
  host: api.radiomast.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Radio Mast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radio Mast, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Radio Mast
provider_slug: radio-mast
slug: radio-mast-domain-security
source_filename: radio-mast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radiomast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 12 02:24:37 2027 GMT\n  hsts: false\n- host: www.radiomast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 12 02:24:37 2027 GMT\n  hsts: false\n- host: api.radiomast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  8 22:51:51 2027 GMT\n  hsts: false\ndomains:\n- domain: radiomast.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radio-mast/security/radio-mast-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Radio
- Streaming
- Analytics
- Audio
- Broadcasting
---
