---
api_specs:
- filename: n2yo-above-api-openapi.yml
  format: yaml
  label: N2YO Above API
  slug: n2yo-above-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n2yo/openapi/n2yo-above-api-openapi.yml
- filename: n2yo-positions-api-openapi.yml
  format: yaml
  label: N2YO Positions API
  slug: n2yo-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n2yo/openapi/n2yo-positions-api-openapi.yml
- filename: n2yo-radio-passes-api-openapi.yml
  format: yaml
  label: N2YO Radio Passes API
  slug: n2yo-radio-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n2yo/openapi/n2yo-radio-passes-api-openapi.yml
- filename: n2yo-tle-api-openapi.yml
  format: yaml
  label: N2YO TLE API
  slug: n2yo-tle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n2yo/openapi/n2yo-tle-api-openapi.yml
- filename: n2yo-visual-passes-api-openapi.yml
  format: yaml
  label: N2YO Visual Passes API
  slug: n2yo-visual-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n2yo/openapi/n2yo-visual-passes-api-openapi.yml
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
  domain: n2yo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 24 16:18:10 2027 GMT
  host: www.n2yo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 20:42:57 2027 GMT
  host: api.n2yo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: N2YO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for N2YO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: N2YO
provider_slug: n2yo
slug: n2yo-domain-security
source_filename: n2yo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.n2yo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 16:18:10 2027 GMT\n  hsts: false\n- host: api.n2yo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:42:57 2027 GMT\n  hsts: false\ndomains:\n- domain: n2yo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/n2yo/security/n2yo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Satellite
- Space
- Tracking
- Satellite Tracking
---
