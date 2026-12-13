---
api_specs:
- filename: airroi-calculator-api-openapi.yml
  format: yaml
  label: AirROI Calculator API
  slug: airroi-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-calculator-api-openapi.yml
- filename: airroi-listings-api-openapi.yml
  format: yaml
  label: AirROI Listings API
  slug: airroi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-listings-api-openapi.yml
- filename: airroi-markets-api-openapi.yml
  format: yaml
  label: AirROI Markets API
  slug: airroi-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-markets-api-openapi.yml
- filename: airroi-price-recommendation-api-openapi.yml
  format: yaml
  label: AirROI Price Recommendation API
  slug: airroi-price-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-price-recommendation-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: airroi.com
  spf: true
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.airroi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AirROI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AirROI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AirROI
provider_slug: airroi
slug: airroi-domain-security
source_filename: airroi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airroi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: airroi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airroi/security/airroi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Analytics
- Real Estate
---
