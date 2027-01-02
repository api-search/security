---
api_specs:
- filename: botspot-trade-llms-txt-api-openapi.yml
  format: yaml
  label: botspot-trade Llms.txt API
  slug: botspot-trade-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botspot-trade/openapi/botspot-trade-llms-txt-api-openapi.yml
- filename: botspot-trade-openapi-json-api-openapi.yml
  format: yaml
  label: botspot-trade Openapi.json API
  slug: botspot-trade-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botspot-trade/openapi/botspot-trade-openapi-json-api-openapi.yml
- filename: botspot-trade-sitemap-xml-api-openapi.yml
  format: yaml
  label: botspot-trade Sitemap.xml API
  slug: botspot-trade-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botspot-trade/openapi/botspot-trade-sitemap-xml-api-openapi.yml
- filename: botspot-trade-well-known-api-openapi.yml
  format: yaml
  label: botspot-trade .well Known API
  slug: botspot-trade-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botspot-trade/openapi/botspot-trade-well-known-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: botspot.trade
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  4 01:06:31 2027 GMT
  host: botspot.trade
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
name: botspot-trade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for botspot-trade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: botspot-trade
provider_slug: botspot-trade
slug: botspot-trade-domain-security
source_filename: botspot-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: botspot.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 01:06:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: botspot.trade\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botspot-trade/security/botspot-trade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Trading
- Bot Builder
- Backtesting
- Trading Platform
---
