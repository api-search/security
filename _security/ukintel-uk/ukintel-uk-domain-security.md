---
api_specs:
- filename: ukintel-uk-free-api-openapi.yml
  format: yaml
  label: ukintel.uk Free API
  slug: ukintel-uk-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukintel-uk/openapi/ukintel-uk-free-api-openapi.yml
- filename: ukintel-uk-wing-1-api-openapi.yml
  format: yaml
  label: ukintel.uk Wing 1 API
  slug: ukintel-uk-wing-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukintel-uk/openapi/ukintel-uk-wing-1-api-openapi.yml
- filename: ukintel-uk-wing-3-api-openapi.yml
  format: yaml
  label: ukintel.uk Wing 3 API
  slug: ukintel-uk-wing-3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukintel-uk/openapi/ukintel-uk-wing-3-api-openapi.yml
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
  domain: ukintel.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 08:50:39 2027 GMT
  host: ukintel.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 20:18:38 2027 GMT
  host: api.ukintel.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ukintel.uk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ukintel.uk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ukintel.uk
provider_slug: ukintel-uk
slug: ukintel-uk-domain-security
source_filename: ukintel-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ukintel.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ukintel.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:18:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ukintel.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ukintel-uk/security/ukintel-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Grant Eligibility
- Pay-per-call
- UK Intelligence
---
