---
api_specs:
- filename: k-agentpay-com-airport-api-openapi.yml
  format: yaml
  label: k-agentpay-com Airport API
  slug: k-agentpay-com-airport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k-agentpay-com/openapi/k-agentpay-com-airport-api-openapi.yml
- filename: k-agentpay-com-kpop-api-openapi.yml
  format: yaml
  label: k-agentpay-com Kpop API
  slug: k-agentpay-com-kpop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k-agentpay-com/openapi/k-agentpay-com-kpop-api-openapi.yml
- filename: k-agentpay-com-seoul-api-openapi.yml
  format: yaml
  label: k-agentpay-com Seoul API
  slug: k-agentpay-com-seoul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k-agentpay-com/openapi/k-agentpay-com-seoul-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: k-agentpay.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 10:21:51 2027 GMT
  host: k-agentpay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 10:21:51 2027 GMT
  host: api.k-agentpay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: k-agentpay-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for k-agentpay-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: k-agentpay-com
provider_slug: k-agentpay-com
slug: k-agentpay-com-domain-security
source_filename: k-agentpay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: k-agentpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:21:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.k-agentpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:21:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: k-agentpay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/k-agentpay-com/security/k-agentpay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Travel
- K-pop
- Data
- South Korea
---
