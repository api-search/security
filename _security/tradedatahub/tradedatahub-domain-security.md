---
api_specs:
- filename: tradedatahub-commerce-api-openapi.yml
  format: yaml
  label: TradeDataHub Public API Commerce API
  slug: tradedatahub-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedatahub/openapi/tradedatahub-commerce-api-openapi.yml
- filename: tradedatahub-datasets-api-openapi.yml
  format: yaml
  label: TradeDataHub Public API Datasets API
  slug: tradedatahub-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedatahub/openapi/tradedatahub-datasets-api-openapi.yml
- filename: tradedatahub-discovery-api-openapi.yml
  format: yaml
  label: TradeDataHub Public API Discovery API
  slug: tradedatahub-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedatahub/openapi/tradedatahub-discovery-api-openapi.yml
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
  domain: tradedatahub.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 10:59:48 2027 GMT
  host: www.tradedatahub.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TradeDataHub Public API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradeDataHub Public API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TradeDataHub Public API
provider_slug: tradedatahub
slug: tradedatahub-domain-security
source_filename: tradedatahub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tradedatahub.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:59:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradedatahub.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradedatahub/security/tradedatahub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- contractor data
- B2B Data
- Business Listings
- Datasets
- CSV
- Lead Generation
- Sales Intelligence
- x402
- Agent-Native
- llms.txt
- OpenAPI
---
