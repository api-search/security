---
api_specs:
- filename: puttshack-logging-controller-api-openapi.yml
  format: yaml
  label: Puttshack Logging Controller API
  slug: puttshack-logging-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puttshack/openapi/puttshack-logging-controller-api-openapi.yml
- filename: puttshack-proxy-controller-api-openapi.yml
  format: yaml
  label: Puttshack Proxy Controller API
  slug: puttshack-proxy-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puttshack/openapi/puttshack-proxy-controller-api-openapi.yml
- filename: puttshack-version-api-openapi.yml
  format: yaml
  label: Puttshack Version API
  slug: puttshack-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puttshack/openapi/puttshack-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: puttshack.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jun 29 15:06:18 2027 GMT
  host: www.puttshack.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Puttshack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Puttshack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Puttshack
provider_slug: puttshack
slug: puttshack-domain-security
source_filename: puttshack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.puttshack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 15:06:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: puttshack.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/puttshack/security/puttshack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mini Golf
- Venue
- Food and Beverage
- Event
- Corporate Events
---
