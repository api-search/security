---
api_specs:
- filename: cumulio-authorize-api-openapi.yml
  format: yaml
  label: Cumulio Authorize API
  slug: cumulio-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-authorize-api-openapi.yml
- filename: cumulio-datasets-api-openapi.yml
  format: yaml
  label: Cumulio Datasets API
  slug: cumulio-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-datasets-api-openapi.yml
- filename: cumulio-exchange-api-openapi.yml
  format: yaml
  label: Cumulio Exchange API
  slug: cumulio-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-exchange-api-openapi.yml
- filename: cumulio-query-api-openapi.yml
  format: yaml
  label: Cumulio Query API
  slug: cumulio-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-query-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: luzmo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: May 20 14:31:17 2027 GMT
  host: www.luzmo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: developer.luzmo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cumulio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cumulio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cumulio
provider_slug: cumulio
slug: cumulio-domain-security
source_filename: cumulio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.luzmo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 14:31:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.luzmo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: luzmo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cumulio/security/cumulio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
