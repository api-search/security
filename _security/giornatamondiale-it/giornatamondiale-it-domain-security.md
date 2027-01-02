---
api_specs:
- filename: giornatamondiale-it-calendar-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Calendar API
  slug: giornatamondiale-it-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-calendar-api-openapi.yml
- filename: giornatamondiale-it-dati-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Dati API
  slug: giornatamondiale-it-dati-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-dati-api-openapi.yml
- filename: giornatamondiale-it-feed-xml-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Feed.xml API
  slug: giornatamondiale-it-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-feed-xml-api-openapi.yml
- filename: giornatamondiale-it-llms-full-txt-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Llms Full.txt API
  slug: giornatamondiale-it-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-llms-full-txt-api-openapi.yml
- filename: giornatamondiale-it-llms-txt-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Llms.txt API
  slug: giornatamondiale-it-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-llms-txt-api-openapi.yml
- filename: giornatamondiale-it-sitemap-md-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Sitemap.md API
  slug: giornatamondiale-it-sitemap-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-sitemap-md-api-openapi.yml
- filename: giornatamondiale-it-sitemap-xml-api-openapi.yml
  format: yaml
  label: Giornata Mondiale Sitemap.xml API
  slug: giornatamondiale-it-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giornatamondiale-it/openapi/giornatamondiale-it-sitemap-xml-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: giornatamondiale.it
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 20:43:11 2027 GMT
  host: giornatamondiale.it
  hsts: true
  hsts_max_age: 86400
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Giornata Mondiale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Giornata Mondiale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Giornata Mondiale
provider_slug: giornatamondiale-it
slug: giornatamondiale-it-domain-security
source_filename: giornatamondiale-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: giornatamondiale.it\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:43:11 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: giornatamondiale.it\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/giornatamondiale-it/security/giornatamondiale-it-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Education
- Culture
- Calendar
- International
---
