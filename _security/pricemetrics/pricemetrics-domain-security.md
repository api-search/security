---
api_specs:
- filename: openapi.yml
  format: yaml
  label: PriceMetrics Pricing API
  slug: pricemetrics-pricing-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/pricemetrics/refs/heads/main/openapi.yml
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
  domain: pricimetrics.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pricemetrics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 17:00:51 2027 GMT
  host: www.pricimetrics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.pricemetrics.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PriceMetrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PriceMetrics, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PriceMetrics
provider_slug: pricemetrics
slug: pricemetrics-domain-security
source_filename: pricemetrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pricimetrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 17:00:51 2027 GMT\n  hsts: false\n- host: api.pricemetrics.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pricimetrics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pricemetrics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pricemetrics/security/pricemetrics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Pricing
- Price Optimization
- Competitive Intelligence
- Revenue Management
- Analytics
- Elasticity Analysis
- Retail
- Commerce
---
