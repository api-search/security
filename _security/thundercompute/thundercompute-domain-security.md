---
api_specs:
- filename: thundercompute-instances-api-openapi.yml
  format: yaml
  label: Thunder Compute Instances API
  slug: thundercompute-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-instances-api-openapi.yml
- filename: thundercompute-pricing-api-openapi.yml
  format: yaml
  label: Thunder Compute Pricing API
  slug: thundercompute-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-pricing-api-openapi.yml
- filename: thundercompute-snapshots-api-openapi.yml
  format: yaml
  label: Thunder Compute Snapshots API
  slug: thundercompute-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-snapshots-api-openapi.yml
- filename: thundercompute-specs-api-openapi.yml
  format: yaml
  label: Thunder Compute Specs API
  slug: thundercompute-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-specs-api-openapi.yml
- filename: thundercompute-ssh-keys-api-openapi.yml
  format: yaml
  label: Thunder Compute SSH Keys API
  slug: thundercompute-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-ssh-keys-api-openapi.yml
- filename: thundercompute-templates-api-openapi.yml
  format: yaml
  label: Thunder Compute Templates API
  slug: thundercompute-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-templates-api-openapi.yml
- filename: thundercompute-tokens-api-openapi.yml
  format: yaml
  label: Thunder Compute Tokens API
  slug: thundercompute-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thundercompute/openapi/thundercompute-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thundercompute.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
hosts:
- cert_expires: Jan 20 01:27:40 2027 GMT
  host: www.thundercompute.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  1 11:21:06 2027 GMT
  host: api.thundercompute.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Thunder Compute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thunder Compute, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Thunder Compute
provider_slug: thundercompute
slug: thundercompute-domain-security
source_filename: thundercompute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thundercompute.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:27:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.thundercompute.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:21:06 2027 GMT\n  hsts: null\ndomains:\n- domain: thundercompute.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - ahrefs\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thundercompute/security/thundercompute-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GPU
- Cloud
- Infrastructure
- Artificial Intelligence
- Compute
---
