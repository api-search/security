---
api_specs:
- filename: opnsense-core-api-openapi.yml
  format: yaml
  label: OPNsense Core API
  slug: opnsense-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opnsense/openapi/opnsense-core-api-openapi.yml
- filename: opnsense-diagnostics-api-openapi.yml
  format: yaml
  label: OPNsense Diagnostics API
  slug: opnsense-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opnsense/openapi/opnsense-diagnostics-api-openapi.yml
- filename: opnsense-firewall-api-openapi.yml
  format: yaml
  label: OPNsense Firewall API
  slug: opnsense-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opnsense/openapi/opnsense-firewall-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: opnsense.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: opnsense.local
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 01:08:36 2027 GMT
  host: opnsense.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 01:21:05 2027 GMT
  host: docs.opnsense.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: opnsense.local
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OPNsense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OPNsense, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OPNsense
provider_slug: opnsense
slug: opnsense-domain-security
source_filename: opnsense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opnsense.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:08:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.opnsense.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 01:21:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: opnsense.local\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: opnsense.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opnsense.local\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx:\
  \ 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opnsense/security/opnsense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Firewall
- Networking
- Security
- VPN
- Routing
- Open Source
---
