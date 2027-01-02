---
api_specs:
- filename: quikr-app-api-openapi.yml
  format: yaml
  label: Quikr App API
  slug: quikr-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quikr/openapi/quikr-app-api-openapi.yml
- filename: quikr-platform-api-openapi.yml
  format: yaml
  label: Quikr Platform API
  slug: quikr-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quikr/openapi/quikr-platform-api-openapi.yml
- filename: quikr-public-api-openapi.yml
  format: yaml
  label: Quikr Public API
  slug: quikr-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quikr/openapi/quikr-public-api-openapi.yml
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
  domain: quikr.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: quikr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 05:41:04 2027 GMT
  host: developer.quikr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.quikr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quikr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quikr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Quikr
provider_slug: quikr
slug: quikr-domain-security
source_filename: quikr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quikr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: developer.quikr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 05:41:04 2027 GMT\n  hsts: false\n- host: api.quikr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: quikr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quikr/security/quikr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Classifieds
- Marketplace
- Real Estate
- Automotive
- Job
- E-Commerce
- India
- Developer Platform
---
