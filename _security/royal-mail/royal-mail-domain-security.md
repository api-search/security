---
api_specs:
- filename: royal-mail-labels-api-openapi.yml
  format: yaml
  label: Royal Mail Labels API
  slug: royal-mail-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/royal-mail/openapi/royal-mail-labels-api-openapi.yml
- filename: royal-mail-manifests-api-openapi.yml
  format: yaml
  label: Royal Mail Manifests API
  slug: royal-mail-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/royal-mail/openapi/royal-mail-manifests-api-openapi.yml
- filename: royal-mail-orders-api-openapi.yml
  format: yaml
  label: Royal Mail Orders API
  slug: royal-mail-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/royal-mail/openapi/royal-mail-orders-api-openapi.yml
- filename: royal-mail-returns-api-openapi.yml
  format: yaml
  label: Royal Mail Returns API
  slug: royal-mail-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/royal-mail/openapi/royal-mail-returns-api-openapi.yml
- filename: royal-mail-version-api-openapi.yml
  format: yaml
  label: Royal Mail Version API
  slug: royal-mail-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/royal-mail/openapi/royal-mail-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: royalmail.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: royalmail.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''royalmail.n'
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: developer.royalmail.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: api.royalmail.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Royal Mail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Royal Mail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Royal Mail
provider_slug: royal-mail
slug: royal-mail-domain-security
source_filename: royal-mail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: royalmail.net\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''royalmail.n'\n  hsts: null\n- host: developer.royalmail.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.royalmail.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: royalmail.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/royal-mail/security/royal-mail-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Shipping
- Postal Services
- Labels
- Tracking
- Logistics
- Barcodes
- Click and Drop
- United Kingdom
---
