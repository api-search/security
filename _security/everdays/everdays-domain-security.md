---
api_specs:
- filename: everdays-core-openapi-generated.yml
  format: yaml
  label: Everdays core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everdays/openapi/_ae-authored/everdays-core-openapi-generated.yml
- filename: everdays-general-openapi-generated.yml
  format: yaml
  label: Everdays general API
  slug: general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everdays/openapi/_ae-authored/everdays-general-openapi-generated.yml
- filename: everdays-v2-openapi-generated.yml
  format: yaml
  label: Everdays v2 API
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everdays/openapi/_ae-authored/everdays-v2-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: everdays.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 11:45:48 2027 GMT
  host: www.everdays.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:09:23 2027 GMT
  host: docs.everdays.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: everdocs.vercel.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Everdays Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Everdays, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Everdays
provider_slug: everdays
slug: everdays-domain-security
source_filename: everdays-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.everdays.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:45:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.everdays.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:09:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: everdocs.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: everdays.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: vercel.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everdays/security/everdays-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Life Insurance
- Whole Life
- Term Life
- Digital Insurance
- Consumer Insurance
---
