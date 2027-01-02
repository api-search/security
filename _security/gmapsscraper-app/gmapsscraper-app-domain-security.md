---
api_specs:
- filename: gmapsscraper-app-openapi-generated.yml
  format: yaml
  label: GMapsScraper API
  slug: gmapsscraper-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsscraper-app/openapi/_ae-authored/gmapsscraper-app-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gmapsscraper.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 10:03:21 2027 GMT
  host: gmapsscraper.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GMapsScraper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GMapsScraper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GMapsScraper
provider_slug: gmapsscraper-app
slug: gmapsscraper-app-domain-security
source_filename: gmapsscraper-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gmapsscraper.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:03:21 2027 GMT\n  hsts: false\ndomains:\n- domain: gmapsscraper.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmapsscraper-app/security/gmapsscraper-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Web Scraping
- Business Leads
- Google Maps
---
