---
api_specs:
- filename: roofcostdata-com-roof-quote-checker-openapi.yml
  format: yaml
  label: Roof Quote Checker Connector
  slug: roof-quote-checker
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roofcostdata-com/openapi/roofcostdata-com-roof-quote-checker-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: roofcostdata.com
  spf: true
hosts:
- cert_expires: Feb 15 02:57:28 2027 GMT
  host: roofcostdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roof Cost Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roof Cost Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Roof Cost Data
provider_slug: roofcostdata-com
slug: roofcostdata-com-domain-security
source_filename: roofcostdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roofcostdata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:57:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: roofcostdata.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roofcostdata-com/security/roofcostdata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Roofing
- Home Improvement
- Construction Costs
- Cost Estimation
- Real Estate
---
