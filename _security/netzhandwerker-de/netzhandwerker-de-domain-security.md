---
api_specs:
- filename: netzhandwerker-de-document-api-openapi.yml
  format: yaml
  label: Netz Handwerker Document API
  slug: netzhandwerker-de-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-document-api-openapi.yml
- filename: netzhandwerker-de-health-api-openapi.yml
  format: yaml
  label: Netz Handwerker Health API
  slug: netzhandwerker-de-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-health-api-openapi.yml
- filename: netzhandwerker-de-ocr-api-openapi.yml
  format: yaml
  label: Netz Handwerker Ocr API
  slug: netzhandwerker-de-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-ocr-api-openapi.yml
- filename: netzhandwerker-de-pricing-api-openapi.yml
  format: yaml
  label: Netz Handwerker Pricing API
  slug: netzhandwerker-de-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-pricing-api-openapi.yml
- filename: netzhandwerker-de-readiness-api-openapi.yml
  format: yaml
  label: Netz Handwerker Readiness API
  slug: netzhandwerker-de-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-readiness-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: netzhandwerker.de
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: halowerk.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 17 07:30:44 2027 GMT
  host: netzhandwerker.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 17 07:30:44 2027 GMT
  host: doc.netzhandwerker.de
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 12:24:21 2027 GMT
  host: doc.halowerk.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Netz Handwerker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netz Handwerker, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Netz Handwerker
provider_slug: netzhandwerker-de
slug: netzhandwerker-de-domain-security
source_filename: netzhandwerker-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netzhandwerker.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:30:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: doc.netzhandwerker.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:30:44 2027 GMT\n  hsts: false\n- host: doc.halowerk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:24:21 2027 GMT\n  hsts: false\ndomains:\n- domain: netzhandwerker.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  -\
  \ 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: halowerk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netzhandwerker-de/security/netzhandwerker-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IT
- Software Development
- AI Automation
- Sensor Solutions
---
