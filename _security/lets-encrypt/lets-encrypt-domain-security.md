---
api_specs:
- filename: lets-encrypt-account-api-openapi.yml
  format: yaml
  label: Let's Encrypt Account API
  slug: lets-encrypt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-account-api-openapi.yml
- filename: lets-encrypt-authorization-api-openapi.yml
  format: yaml
  label: Let's Encrypt Authorization API
  slug: lets-encrypt-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-authorization-api-openapi.yml
- filename: lets-encrypt-certificate-api-openapi.yml
  format: yaml
  label: Let's Encrypt Certificate API
  slug: lets-encrypt-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-certificate-api-openapi.yml
- filename: lets-encrypt-challenge-api-openapi.yml
  format: yaml
  label: Let's Encrypt Challenge API
  slug: lets-encrypt-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-challenge-api-openapi.yml
- filename: lets-encrypt-directory-api-openapi.yml
  format: yaml
  label: Let's Encrypt Directory API
  slug: lets-encrypt-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-directory-api-openapi.yml
- filename: lets-encrypt-nonce-api-openapi.yml
  format: yaml
  label: Let's Encrypt Nonce API
  slug: lets-encrypt-nonce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-nonce-api-openapi.yml
- filename: lets-encrypt-order-api-openapi.yml
  format: yaml
  label: Let's Encrypt Order API
  slug: lets-encrypt-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lets-encrypt/openapi/lets-encrypt-order-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "www.digicert.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: letsencrypt.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Mar  7 18:53:15 2027 GMT
  host: www.letsencrypt.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 18:53:15 2027 GMT
  host: letsencrypt.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 14:05:08 2027 GMT
  host: acme-v02.api.letsencrypt.org
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Let's Encrypt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Let''s Encrypt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Let's Encrypt
provider_slug: lets-encrypt
slug: lets-encrypt-domain-security
source_filename: lets-encrypt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.letsencrypt.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: letsencrypt.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: acme-v02.api.letsencrypt.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:05:08 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: letsencrypt.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"www.digicert.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lets-encrypt/security/lets-encrypt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Certificates
- Linux Foundation
- Security
- TLS
- ACME
- PKI
---
