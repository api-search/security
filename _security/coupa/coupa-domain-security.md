---
api_specs:
- filename: coupa-treasury-api-openapi.yml
  format: yaml
  label: Coupa Treasury API
  slug: coupa-treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupa/openapi/coupa-treasury-api-openapi.yml
- filename: coupa-invoices-api-openapi.yml
  format: yaml
  label: Coupa Invoices API
  slug: coupa-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupa/openapi/coupa-invoices-api-openapi.yml
- filename: coupa-purchase-orders-api-openapi.yml
  format: yaml
  label: Coupa Purchase Orders API
  slug: coupa-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupa/openapi/coupa-purchase-orders-api-openapi.yml
- filename: coupa-requisitions-api-openapi.yml
  format: yaml
  label: Coupa Requisitions API
  slug: coupa-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupa/openapi/coupa-requisitions-api-openapi.yml
- filename: coupa-suppliers-api-openapi.yml
  format: yaml
  label: Coupa Suppliers API
  slug: coupa-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupa/openapi/coupa-suppliers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coupa.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - postman
  - slack
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: coupahost.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 27 01:52:26 2027 GMT
  host: coupa.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 00:17:50 2027 GMT
  host: compass.coupa.com
  hsts: null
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
- host: instance.coupahost.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coupa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coupa, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coupa
provider_slug: coupa
slug: coupa-domain-security
source_filename: coupa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coupa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:52:26 2027 GMT\n  hsts: null\n- host: compass.coupa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:17:50 2027 GMT\n  hsts: null\n- host: instance.coupahost.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: coupa.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  -\
  \ google\n  - microsoft\n  - miro\n  - postman\n  - slack\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: coupahost.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coupa/security/coupa-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- BSM
- Business Spend Management
- Cloud Platform
- Enterprise
- Financial Management
- Invoicing
- Procurement
- Supply Chain
---
