---
api_specs:
- filename: wren-credits-api-openapi.yml
  format: yaml
  label: Wren Credits API
  slug: wren-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-credits-api-openapi.yml
- filename: wren-offset-orders-api-openapi.yml
  format: yaml
  label: Wren Offset Orders API
  slug: wren-offset-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-offset-orders-api-openapi.yml
- filename: wren-portfolios-api-openapi.yml
  format: yaml
  label: Wren Portfolios API
  slug: wren-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-portfolios-api-openapi.yml
- filename: wren-project-donations-api-openapi.yml
  format: yaml
  label: Wren Project Donations API
  slug: wren-project-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-project-donations-api-openapi.yml
- filename: wren-project-orders-api-openapi.yml
  format: yaml
  label: Wren Project Orders API
  slug: wren-project-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-project-orders-api-openapi.yml
- filename: wren-purchases-api-openapi.yml
  format: yaml
  label: Wren Purchases API
  slug: wren-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-purchases-api-openapi.yml
- filename: wren-tree-orders-api-openapi.yml
  format: yaml
  label: Wren Tree Orders API
  slug: wren-tree-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wren/openapi/wren-tree-orders-api-openapi.yml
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
  domain: projectwren.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wren.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  8 18:25:22 2027 GMT
  host: projectwren.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:49:14 2027 GMT
  host: www.wren.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wren Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wren, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wren
provider_slug: wren
slug: wren-domain-security
source_filename: wren-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projectwren.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:25:22 2027 GMT\n  hsts: false\n- host: www.wren.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:49:14 2027 GMT\n  hsts: false\ndomains:\n- domain: projectwren.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wren.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wren/security/wren-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
