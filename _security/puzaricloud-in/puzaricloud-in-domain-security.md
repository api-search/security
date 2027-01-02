---
api_specs:
- filename: puzaricloud-in-config-api-openapi.yml
  format: yaml
  label: puzaricloud-in Config API
  slug: puzaricloud-in-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-config-api-openapi.yml
- filename: puzaricloud-in-heartbeats-api-openapi.yml
  format: yaml
  label: puzaricloud-in Heartbeats API
  slug: puzaricloud-in-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-heartbeats-api-openapi.yml
- filename: puzaricloud-in-licensing-api-openapi.yml
  format: yaml
  label: puzaricloud-in Licensing API
  slug: puzaricloud-in-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-licensing-api-openapi.yml
- filename: puzaricloud-in-monitors-api-openapi.yml
  format: yaml
  label: puzaricloud-in Monitors API
  slug: puzaricloud-in-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-monitors-api-openapi.yml
- filename: puzaricloud-in-partner-api-api-openapi.yml
  format: yaml
  label: puzaricloud-in Partner API
  slug: puzaricloud-in-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-partner-api-api-openapi.yml
- filename: puzaricloud-in-private-locations-api-openapi.yml
  format: yaml
  label: puzaricloud-in private locations API
  slug: puzaricloud-in-private-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-private-locations-api-openapi.yml
- filename: puzaricloud-in-resources-api-openapi.yml
  format: yaml
  label: puzaricloud-in Resources API
  slug: puzaricloud-in-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-resources-api-openapi.yml
- filename: puzaricloud-in-servers-api-openapi.yml
  format: yaml
  label: puzaricloud-in Servers API
  slug: puzaricloud-in-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puzaricloud-in/openapi/puzaricloud-in-servers-api-openapi.yml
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
  domain: puzaricloud.in
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 09:34:54 2027 GMT
  host: puzaricloud.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: puzaricloud-in Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for puzaricloud-in, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: puzaricloud-in
provider_slug: puzaricloud-in
slug: puzaricloud-in-domain-security
source_filename: puzaricloud-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: puzaricloud.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:34:54 2027 GMT\n  hsts: null\ndomains:\n- domain: puzaricloud.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/puzaricloud-in/security/puzaricloud-in-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Monitoring
- Software-as-a-Service
- India
- Alerts
---
