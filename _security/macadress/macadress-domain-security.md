---
api_specs:
- filename: macadress-healthz-api-openapi.yml
  format: yaml
  label: 'MAC Address Lookup: Find Vendor, OUI & Device Type Healthz API'
  slug: macadress-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macadress/openapi/macadress-healthz-api-openapi.yml
- filename: macadress-mac-api-openapi.yml
  format: yaml
  label: 'MAC Address Lookup: Find Vendor, OUI & Device Type Mac API'
  slug: macadress-mac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macadress/openapi/macadress-mac-api-openapi.yml
- filename: macadress-vendors-api-openapi.yml
  format: yaml
  label: 'MAC Address Lookup: Find Vendor, OUI & Device Type Vendors API'
  slug: macadress-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macadress/openapi/macadress-vendors-api-openapi.yml
- filename: macadress-vendor-api-openapi.yml
  format: yaml
  label: 'MAC Address Lookup: Find Vendor, OUI & Device Type Vendor API'
  slug: macadress-vendor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macadress/openapi/macadress-vendor-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: macadress.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 23:02:27 2027 GMT
  host: www.macadress.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 20:10:12 2027 GMT
  host: macadress.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:02:27 2027 GMT
  host: api.macadress.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 'MAC Address Lookup: Find Vendor, OUI & Device Type Domain Security'
name_suffix: Domain Security
overview: 'Domain security posture for MAC Address Lookup: Find Vendor, OUI & Device Type, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 'MAC Address Lookup: Find Vendor, OUI & Device Type'
provider_slug: macadress
slug: macadress-domain-security
source_filename: macadress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.macadress.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:02:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: macadress.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:10:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.macadress.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:02:27 2027 GMT\n  hsts: null\ndomains:\n- domain: macadress.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/macadress/security/macadress-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Networking
- Network Access Control
- Security
- SecOps
- IoT
- Device Fleet Management
- MDM
- Reference Data
- IEEE OUI Lookup
- Developer Tools
- MCP
- Agent-Native
---
