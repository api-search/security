---
api_specs:
- filename: wyzant-data-feed-api-openapi.yml
  format: yaml
  label: Wyzant Data Feed API
  slug: wyzant-data-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyzant/openapi/wyzant-data-feed-api-openapi.yml
- filename: wyzant-search-api-openapi.yml
  format: yaml
  label: Wyzant Search API
  slug: wyzant-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wyzant/openapi/wyzant-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wyzant.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 14:51:27 2027 GMT
  host: www.wyzant.com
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
- cert_expires: Feb 18 14:51:27 2027 GMT
  host: support.wyzant.com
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
- cert_expires: Feb 18 14:51:27 2027 GMT
  host: data.wyzant.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wyzant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wyzant, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wyzant
provider_slug: wyzant
slug: wyzant-domain-security
source_filename: wyzant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wyzant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:51:27 2027 GMT\n  hsts: false\n- host: support.wyzant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:51:27 2027 GMT\n  hsts: false\n- host: data.wyzant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:51:27 2027 GMT\n  hsts: false\ndomains:\n- domain: wyzant.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n\
  \  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wyzant/security/wyzant-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Tutoring
- Education
- Marketplace
- Tutors
- EdTech
- Affiliates
- Partner API
- Data Feed
---
