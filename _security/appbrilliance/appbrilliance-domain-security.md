---
api_specs:
- filename: appbrilliance-ping-api-openapi.yml
  format: yaml
  label: AppBrilliance Ping API
  slug: appbrilliance-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appbrilliance/openapi/appbrilliance-ping-api-openapi.yml
- filename: appbrilliance-transaction-api-openapi.yml
  format: yaml
  label: AppBrilliance Transaction API
  slug: appbrilliance-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appbrilliance/openapi/appbrilliance-transaction-api-openapi.yml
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
  domain: appbrilliance.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: securenet.live
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 03:09:09 2027 GMT
  host: appbrilliance.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 03:04:43 2027 GMT
  host: dev.appbrilliance.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: customer.api.securenet.live
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AppBrilliance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppBrilliance, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AppBrilliance
provider_slug: appbrilliance
slug: appbrilliance-domain-security
source_filename: appbrilliance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appbrilliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:09:09 2027 GMT\n  hsts: false\n- host: dev.appbrilliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 11 03:04:43 2027 GMT\n  hsts: false\n- host: customer.api.securenet.live\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: appbrilliance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: securenet.live\n  dnssec: false\n  caa: []\n  spf:\
  \ false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appbrilliance/security/appbrilliance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Fintech
- Agentic Payments
- Open Banking
- Enterprise
---
