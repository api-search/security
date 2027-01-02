---
api_specs:
- filename: temi-authentication-api-openapi.yml
  format: yaml
  label: Temi Authentication API
  slug: temi-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-authentication-api-openapi.yml
- filename: temi-robots-api-openapi.yml
  format: yaml
  label: Temi Robots API
  slug: temi-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-robots-api-openapi.yml
- filename: temi-sequence-media-api-openapi.yml
  format: yaml
  label: Temi Sequence Media API
  slug: temi-sequence-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-sequence-media-api-openapi.yml
- filename: temi-sequences-api-openapi.yml
  format: yaml
  label: Temi Sequences API
  slug: temi-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-sequences-api-openapi.yml
- filename: temi-webhooks-api-openapi.yml
  format: yaml
  label: Temi Webhooks API
  slug: temi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: robotemi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 16:27:12 2027 GMT
  host: robotemi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Temi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Temi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Temi
provider_slug: temi
slug: temi-domain-security
source_filename: temi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: robotemi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:27:12 2027 GMT\n  hsts: false\ndomains:\n- domain: robotemi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/temi/security/temi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Robotics
- Service Robots
- Healthcare
- Hospitality
- Android SDK
- Autonomous Navigation
- Telepresence
---
