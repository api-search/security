---
api_specs:
- filename: herascrape-com-public-api-openapi.yml
  format: yaml
  label: herascrape Public API
  slug: herascrape-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herascrape-com/openapi/herascrape-com-public-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: herascrape.com
  spf: true
hosts:
- cert_expires: Feb  4 10:08:14 2027 GMT
  host: herascrape.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: herascrape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for herascrape, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: herascrape
provider_slug: herascrape-com
slug: herascrape-com-domain-security
source_filename: herascrape-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: herascrape.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:08:14 2027 GMT\n  hsts: false\ndomains:\n- domain: herascrape.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/herascrape-com/security/herascrape-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Instagram
- Web Scraping
- Data
---
