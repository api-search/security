---
api_specs:
- filename: rootline-core-openapi-generated.yml
  format: yaml
  label: Rootline core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootline/openapi/_ae-authored/rootline-core-openapi-generated.yml
- filename: rootline-in-person-payments-openapi-generated.yml
  format: yaml
  label: Rootline in person payments API
  slug: in-person-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootline/openapi/_ae-authored/rootline-in-person-payments-openapi-generated.yml
- filename: rootline-payments-openapi-generated.yml
  format: yaml
  label: Rootline payments API
  slug: payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootline/openapi/_ae-authored/rootline-payments-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:caa-violations@rootline.com"
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rootline.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 12:59:25 2027 GMT
  host: rootline.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: docs.rootline.com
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
- cert_expires: Feb 23 02:57:34 2027 GMT
  host: payment-api.staging.rootline.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rootline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rootline, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Rootline
provider_slug: rootline
slug: rootline-domain-security
source_filename: rootline-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rootline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 12:59:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.rootline.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\n- host: payment-api.staging.rootline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:57:34 2027 GMT\n  hsts: null\ndomains:\n- domain: rootline.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:caa-violations@rootline.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rootline/security/rootline-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Fintech
- Embedded Payments
- Platform
---
