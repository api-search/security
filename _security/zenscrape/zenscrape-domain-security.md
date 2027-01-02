---
api_specs:
- filename: zenscrape-account-api-openapi.yml
  format: yaml
  label: Zenscrape Account API
  slug: zenscrape-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenscrape/openapi/zenscrape-account-api-openapi.yml
- filename: zenscrape-scrape-api-openapi.yml
  format: yaml
  label: Zenscrape Scrape API
  slug: zenscrape-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenscrape/openapi/zenscrape-scrape-api-openapi.yml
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
  domain: zenscrape.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 23:26:19 2027 GMT
  host: zenscrape.com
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
- cert_expires: Feb 22 23:26:19 2027 GMT
  host: app.zenscrape.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zenscrape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zenscrape, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zenscrape
provider_slug: zenscrape
slug: zenscrape-domain-security
source_filename: zenscrape-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:26:19 2027 GMT\n  hsts: false\n- host: app.zenscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:26:19 2027 GMT\n  hsts: false\ndomains:\n- domain: zenscrape.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenscrape/security/zenscrape-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Scraping
- Proxy
- HTML
- Data Extraction
- JavaScript Rendering
---
