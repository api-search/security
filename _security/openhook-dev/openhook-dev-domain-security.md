---
api_specs:
- filename: openhook-dev-channel-files-api-openapi.yml
  format: yaml
  label: Openhook Channel Files API
  slug: openhook-dev-channel-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-channel-files-api-openapi.yml
- filename: openhook-dev-channels-api-openapi.yml
  format: yaml
  label: Openhook Channels API
  slug: openhook-dev-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-channels-api-openapi.yml
- filename: openhook-dev-health-api-openapi.yml
  format: yaml
  label: Openhook Health API
  slug: openhook-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-health-api-openapi.yml
- filename: openhook-dev-tools-api-openapi.yml
  format: yaml
  label: Openhook Tools API
  slug: openhook-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhook-dev/openapi/openhook-dev-tools-api-openapi.yml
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
  domain: openhook.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 11:34:34 2027 GMT
  host: openhook.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Openhook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Openhook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Openhook
provider_slug: openhook-dev
slug: openhook-dev-domain-security
source_filename: openhook-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openhook.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:34:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openhook.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openhook-dev/security/openhook-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Relay
- Open Source
- Private channel
---
