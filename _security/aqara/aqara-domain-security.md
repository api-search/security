---
api_specs:
- filename: aqara-automation-api-openapi.yml
  format: yaml
  label: Aqara Automation API
  slug: aqara-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqara/openapi/aqara-automation-api-openapi.yml
- filename: aqara-device-api-openapi.yml
  format: yaml
  label: Aqara Device API
  slug: aqara-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqara/openapi/aqara-device-api-openapi.yml
- filename: aqara-gateway-api-openapi.yml
  format: yaml
  label: Aqara Gateway API
  slug: aqara-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqara/openapi/aqara-gateway-api-openapi.yml
- filename: aqara-space-api-openapi.yml
  format: yaml
  label: Aqara Space API
  slug: aqara-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqara/openapi/aqara-space-api-openapi.yml
- filename: aqara-studio-api-openapi.yml
  format: yaml
  label: Aqara Studio API
  slug: aqara-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqara/openapi/aqara-studio-api-openapi.yml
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
  domain: aqara.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 22:35:35 2027 GMT
  host: www.aqara.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: developer.aqara.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aqara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aqara, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aqara
provider_slug: aqara
slug: aqara-domain-security
source_filename: aqara-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aqara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:35:35 2027 GMT\n  hsts: false\n- host: developer.aqara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: aqara.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aqara/security/aqara-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Smart Home
- IoT
- Consumer Electronics
- Home Automation
- Security
---
