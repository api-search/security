---
api_specs:
- filename: damolive-com-health-api-openapi.yml
  format: yaml
  label: DAMO Health API
  slug: damolive-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damolive-com/openapi/damolive-com-health-api-openapi.yml
- filename: damolive-com-market-state-api-openapi.yml
  format: yaml
  label: DAMO Market State API
  slug: damolive-com-market-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damolive-com/openapi/damolive-com-market-state-api-openapi.yml
- filename: damolive-com-states-api-openapi.yml
  format: yaml
  label: DAMO States API
  slug: damolive-com-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damolive-com/openapi/damolive-com-states-api-openapi.yml
- filename: damolive-com-symbols-api-openapi.yml
  format: yaml
  label: DAMO Symbols API
  slug: damolive-com-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damolive-com/openapi/damolive-com-symbols-api-openapi.yml
- filename: damolive-com-well-known-api-openapi.yml
  format: yaml
  label: DAMO .well Known API
  slug: damolive-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damolive-com/openapi/damolive-com-well-known-api-openapi.yml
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
  domain: damolive.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 12:00:03 2027 GMT
  host: damolive.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 12:00:03 2027 GMT
  host: api.damolive.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DAMO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DAMO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DAMO
provider_slug: damolive-com
slug: damolive-com-domain-security
source_filename: damolive-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: damolive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:00:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.damolive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:00:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: damolive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/damolive-com/security/damolive-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Market Data
- Artificial Intelligence
- Analytics
- Trading
---
