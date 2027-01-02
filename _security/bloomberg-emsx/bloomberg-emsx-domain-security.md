---
api_specs:
- filename: bloomberg-emsx-brokers-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Brokers API
  slug: bloomberg-emsx-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-brokers-api-openapi.yml
- filename: bloomberg-emsx-field-lists-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Field Lists API
  slug: bloomberg-emsx-field-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-field-lists-api-openapi.yml
- filename: bloomberg-emsx-fills-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Fills API
  slug: bloomberg-emsx-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-fills-api-openapi.yml
- filename: bloomberg-emsx-orders-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Orders API
  slug: bloomberg-emsx-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-orders-api-openapi.yml
- filename: bloomberg-emsx-routes-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Routes API
  slug: bloomberg-emsx-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-routes-api-openapi.yml
- filename: bloomberg-emsx-teams-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Teams API
  slug: bloomberg-emsx-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:reportvuln@bloomberg.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bloomberg.com
  mta_sts: false
  mx: 4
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
  - openai
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: bloomberg.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: www.bloomberg.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: emsx-api-doc.readthedocs.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bloomberg EMSX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bloomberg EMSX, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bloomberg EMSX
provider_slug: bloomberg-emsx
slug: bloomberg-emsx-domain-security
source_filename: bloomberg-emsx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bloomberg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\n- host: www.bloomberg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\n- host: emsx-api-doc.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bloomberg.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:reportvuln@bloomberg.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-emsx/security/bloomberg-emsx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bloomberg
- Execution Management
- Financial Services
- Order Management
- Trading
---
