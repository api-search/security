---
api_specs:
- filename: semscraper-com-openapi-generated.yml
  format: yaml
  label: semscraper-com API
  slug: semscraper-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semscraper-com/openapi/_ae-authored/semscraper-com-openapi-generated.yml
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
  domain: semscraper.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: www.semscraper.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 04:53:10 2027 GMT
  host: api.semscraper.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: semscraper-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for semscraper-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: semscraper-com
provider_slug: semscraper-com
slug: semscraper-com-domain-security
source_filename: semscraper-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.semscraper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: false\n- host: api.semscraper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 04:53:10 2027 GMT\n  hsts: null\ndomains:\n- domain: semscraper.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semscraper-com/security/semscraper-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- SERP
- Google Maps
- AI-Overviews
- Bulk Processing
---
