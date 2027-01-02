---
api_specs:
- filename: withlocals-availability-api-openapi.yml
  format: yaml
  label: Withlocals Availability API
  slug: withlocals-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withlocals/openapi/withlocals-availability-api-openapi.yml
- filename: withlocals-bookings-api-openapi.yml
  format: yaml
  label: Withlocals Bookings API
  slug: withlocals-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withlocals/openapi/withlocals-bookings-api-openapi.yml
- filename: withlocals-products-api-openapi.yml
  format: yaml
  label: Withlocals Products API
  slug: withlocals-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withlocals/openapi/withlocals-products-api-openapi.yml
- filename: withlocals-supplier-api-openapi.yml
  format: yaml
  label: Withlocals Supplier API
  slug: withlocals-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withlocals/openapi/withlocals-supplier-api-openapi.yml
- filename: withlocals-webhooks-api-openapi.yml
  format: yaml
  label: Withlocals Webhooks API
  slug: withlocals-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withlocals/openapi/withlocals-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withlocals.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 23:21:02 2027 GMT
  host: www.withlocals.com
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
- cert_expires: Feb 23 17:58:46 2027 GMT
  host: developers.withlocals.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:21:02 2027 GMT
  host: test-api.withlocals.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Withlocals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Withlocals, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Withlocals
provider_slug: withlocals
slug: withlocals-domain-security
source_filename: withlocals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.withlocals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:21:02 2027 GMT\n  hsts: false\n- host: developers.withlocals.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:58:46 2027 GMT\n  hsts: false\n- host: test-api.withlocals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:21:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: withlocals.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withlocals/security/withlocals-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Tours
- Experience
- Tourism
- Marketplace
- Partner API
---
