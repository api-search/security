---
api_specs:
- filename: openhab-configuration-openapi-generated.yml
  format: yaml
  label: openHAB Configuration Overview API
  slug: configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhab/openapi/_ae-authored/openhab-configuration-openapi-generated.yml
- filename: openhab-installation-openapi-generated.yml
  format: yaml
  label: openHAB Installation Overview API
  slug: installation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhab/openapi/_ae-authored/openhab-installation-openapi-generated.yml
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
  domain: openhab.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 12:23:46 2027 GMT
  host: openhab.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 12:23:46 2027 GMT
  host: www.openhab.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: openHAB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for openHAB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: openHAB
provider_slug: openhab
slug: openhab-domain-security
source_filename: openhab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openhab.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:23:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.openhab.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:23:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openhab.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openhab/security/openhab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Home Automation
- Open Source
- IoT
- Smart Home
- Vendor Agnostic
---
