---
api_specs:
- filename: invoicedataextraction-com-credits-api-openapi.yml
  format: yaml
  label: Invoice Data Extraction Credits API
  slug: invoicedataextraction-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicedataextraction-com/openapi/invoicedataextraction-com-credits-api-openapi.yml
- filename: invoicedataextraction-com-extractions-api-openapi.yml
  format: yaml
  label: Invoice Data Extraction Extractions API
  slug: invoicedataextraction-com-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicedataextraction-com/openapi/invoicedataextraction-com-extractions-api-openapi.yml
- filename: invoicedataextraction-com-uploads-api-openapi.yml
  format: yaml
  label: Invoice Data Extraction Uploads API
  slug: invoicedataextraction-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicedataextraction-com/openapi/invoicedataextraction-com-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: invoicedataextraction.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 09:19:25 2027 GMT
  host: invoicedataextraction.com
  hsts: false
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
- cert_expires: Jan 26 11:31:55 2027 GMT
  host: api.invoicedataextraction.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Invoice Data Extraction Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invoice Data Extraction, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Invoice Data Extraction
provider_slug: invoicedataextraction-com
slug: invoicedataextraction-com-domain-security
source_filename: invoicedataextraction-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invoicedataextraction.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:19:25 2027 GMT\n  hsts: false\n- host: api.invoicedataextraction.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:31:55 2027 GMT\n  hsts: null\ndomains:\n- domain: invoicedataextraction.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invoicedataextraction-com/security/invoicedataextraction-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Artificial Intelligence
- Data Extraction
- Invoicing
- Automation
---
