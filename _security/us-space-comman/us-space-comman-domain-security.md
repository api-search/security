---
api_specs:
- filename: us-space-comman-authentication-api-openapi.yml
  format: yaml
  label: US Space Command Authentication API
  slug: us-space-comman-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-space-comman/openapi/us-space-comman-authentication-api-openapi.yml
- filename: us-space-comman-conjunction-data-api-openapi.yml
  format: yaml
  label: US Space Command Conjunction Data API
  slug: us-space-comman-conjunction-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-space-comman/openapi/us-space-comman-conjunction-data-api-openapi.yml
- filename: us-space-comman-decay-and-reentry-api-openapi.yml
  format: yaml
  label: US Space Command Decay and Reentry API
  slug: us-space-comman-decay-and-reentry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-space-comman/openapi/us-space-comman-decay-and-reentry-api-openapi.yml
- filename: us-space-comman-general-perturbations-api-openapi.yml
  format: yaml
  label: US Space Command General Perturbations API
  slug: us-space-comman-general-perturbations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-space-comman/openapi/us-space-comman-general-perturbations-api-openapi.yml
- filename: us-space-comman-satellite-catalog-api-openapi.yml
  format: yaml
  label: US Space Command Satellite Catalog API
  slug: us-space-comman-satellite-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-space-comman/openapi/us-space-comman-satellite-catalog-api-openapi.yml
- filename: us-space-comman-space-object-history-api-openapi.yml
  format: yaml
  label: US Space Command Space Object History API
  slug: us-space-comman-space-object-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-space-comman/openapi/us-space-comman-space-object-history-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: space-track.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 10:44:19 2027 GMT
  host: www.space-track.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: US Space Command Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Space Command, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: US Space Command
provider_slug: us-space-comman
slug: us-space-comman-domain-security
source_filename: us-space-comman-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.space-track.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:44:19 2027 GMT\n  hsts: false\ndomains:\n- domain: space-track.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-space-comman/security/us-space-comman-domain-security.yml
summary_line: TLSv1.3
tags:
- Federal Government
- Space
- Space Situational Awareness
- Satellite Tracking
- Open Data
---
