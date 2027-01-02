---
api_specs:
- filename: quasar-cluster-api-openapi.yml
  format: yaml
  label: Quasar Cluster API
  slug: quasar-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-cluster-api-openapi.yml
- filename: quasar-login-api-openapi.yml
  format: yaml
  label: Quasar Login API
  slug: quasar-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-login-api-openapi.yml
- filename: quasar-max-in-buffer-size-api-openapi.yml
  format: yaml
  label: Quasar Max In Buffer Size API
  slug: quasar-max-in-buffer-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-max-in-buffer-size-api-openapi.yml
- filename: quasar-option-api-openapi.yml
  format: yaml
  label: Quasar Option API
  slug: quasar-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-option-api-openapi.yml
- filename: quasar-parallelism-api-openapi.yml
  format: yaml
  label: Quasar Parallelism API
  slug: quasar-parallelism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-parallelism-api-openapi.yml
- filename: quasar-prometheus-api-openapi.yml
  format: yaml
  label: Quasar Prometheus API
  slug: quasar-prometheus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-prometheus-api-openapi.yml
- filename: quasar-query-api-openapi.yml
  format: yaml
  label: Quasar Query API
  slug: quasar-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-query-api-openapi.yml
- filename: quasar-status-api-openapi.yml
  format: yaml
  label: Quasar Status API
  slug: quasar-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-status-api-openapi.yml
- filename: quasar-tables-api-openapi.yml
  format: yaml
  label: Quasar Tables API
  slug: quasar-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-tables-api-openapi.yml
- filename: quasar-tags-api-openapi.yml
  format: yaml
  label: Quasar Tags API
  slug: quasar-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quasar/openapi/quasar-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: quasar.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - openai
hosts:
- cert_expires: Feb 23 23:04:18 2027 GMT
  host: quasar.ai
  hsts: false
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
- cert_expires: Feb 19 16:45:51 2027 GMT
  host: doc.quasar.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quasar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quasar, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Quasar
provider_slug: quasar
slug: quasar-domain-security
source_filename: quasar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quasar.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:04:18 2027 GMT\n  hsts: false\n- host: doc.quasar.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:45:51 2027 GMT\n  hsts: false\ndomains:\n- domain: quasar.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quasar/security/quasar-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Time Series Database
- Database
- Analytics
- Infrastructure
- Real-Time Data
- Aerospace
- Finance
---
