---
api_specs:
- filename: application-platform-doppelt-digital-api-api-openapi.yml
  format: yaml
  label: doppelt.digital Doppelt.digital API
  slug: application-platform-doppelt-digital-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/application-platform/openapi/application-platform-doppelt-digital-api-api-openapi.yml
- filename: application-platform-install-api-openapi.yml
  format: yaml
  label: doppelt.digital Install API
  slug: application-platform-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/application-platform/openapi/application-platform-install-api-openapi.yml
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
  domain: application-platform.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mainpath.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:25:54 2027 GMT
  host: application-platform.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:28:24 2027 GMT
  host: www.mainpath.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:27:36 2027 GMT
  host: api.mainpath.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: doppelt.digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for doppelt.digital, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: doppelt.digital
provider_slug: application-platform
slug: application-platform-domain-security
source_filename: application-platform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: application-platform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:25:54 2027 GMT\n  hsts: false\n- host: www.mainpath.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:28:24 2027 GMT\n  hsts: false\n- host: api.mainpath.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:27:36 2027 GMT\n  hsts: null\ndomains:\n- domain: application-platform.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mainpath.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/application-platform/security/application-platform-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Low-Code
- Development Platform
- Cloud Hosting
- European SaaS
- Automation
---
