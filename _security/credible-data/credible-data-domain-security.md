---
api_specs:
- filename: credible-data-admin-api-reference-openapi-generated.yml
  format: yaml
  label: Credible Data Admin API Reference API
  slug: admin-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credible-data/openapi/_ae-authored/credible-data-admin-api-reference-openapi-generated.yml
- filename: credible-data-data-api-reference-openapi-generated.yml
  format: yaml
  label: Credible Data Data API Reference API
  slug: data-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credible-data/openapi/_ae-authored/credible-data-data-api-reference-openapi-generated.yml
- filename: credible-data-openapi-generated.yml
  format: yaml
  label: Credible Data API
  slug: full-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credible-data/openapi/_ae-authored/credible-data-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 iodef "mailto:security@credibledata.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: credibledata.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  9 03:31:48 2027 GMT
  host: www.credibledata.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Credible Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credible Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Credible Data
provider_slug: credible-data
slug: credible-data-domain-security
source_filename: credible-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.credibledata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:31:48 2027 GMT\n  hsts: false\ndomains:\n- domain: credibledata.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 iodef \"mailto:security@credibledata.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credible-data/security/credible-data-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Data Analytics
- Machine Learning
- Analytics Engine
- Platform
---
