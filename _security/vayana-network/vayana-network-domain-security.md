---
api_specs:
- filename: vayana-network-authorization-suite-api-openapi.yml
  format: yaml
  label: Vayana Network Authorization Suite API
  slug: vayana-network-authorization-suite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vayana-network/openapi/vayana-network-authorization-suite-api-openapi.yml
- filename: vayana-network-compliance-suite-api-openapi.yml
  format: yaml
  label: Vayana Network Compliance Suite API
  slug: vayana-network-compliance-suite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vayana-network/openapi/vayana-network-compliance-suite-api-openapi.yml
- filename: vayana-network-support-suite-api-openapi.yml
  format: yaml
  label: Vayana Network Support Suite API
  slug: vayana-network-support-suite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vayana-network/openapi/vayana-network-support-suite-api-openapi.yml
- filename: vayana-network-verification-suite-api-openapi.yml
  format: yaml
  label: Vayana Network Verification Suite API
  slug: vayana-network-verification-suite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vayana-network/openapi/vayana-network-verification-suite-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vayana.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jun 19 14:52:47 2027 GMT
  host: www.vayana.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 05:24:19 2027 GMT
  host: docs.enriched-api.vayana.com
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
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: live.enriched-api.vayana.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vayana Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vayana Network, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vayana Network
provider_slug: vayana-network
slug: vayana-network-domain-security
source_filename: vayana-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vayana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 14:52:47 2027 GMT\n  hsts: false\n- host: docs.enriched-api.vayana.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:24:19 2027 GMT\n  hsts: false\n- host: live.enriched-api.vayana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vayana.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vayana-network/security/vayana-network-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Trade Finance
- Supply Chain Finance
- Tax Compliance
- E-Invoicing
- GST
- Identity Verification
- KYC
- India
- Embedded Finance
- Government
- Logistics
---
