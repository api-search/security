---
api_specs:
- filename: soax-web-data-api-openapi.yml
  format: yaml
  label: SOAX Web Data API
  slug: soax-web-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-web-data-api-openapi.yml
- filename: soax-ecommerce-data-api-openapi.yml
  format: yaml
  label: SOAX Ecommerce Data API
  slug: soax-ecommerce-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-ecommerce-data-api-openapi.yml
- filename: soax-geo-targeting-api-openapi.yml
  format: yaml
  label: SOAX Geo Targeting API
  slug: soax-geo-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-geo-targeting-api-openapi.yml
- filename: soax-ip-whitelist-api-openapi.yml
  format: yaml
  label: SOAX IP Whitelist API
  slug: soax-ip-whitelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-ip-whitelist-api-openapi.yml
- filename: soax-serp-data-api-openapi.yml
  format: yaml
  label: SOAX SERP Data API
  slug: soax-serp-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-serp-data-api-openapi.yml
- filename: soax-account-api-openapi.yml
  format: yaml
  label: SOAX Account API
  slug: soax-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-account-api-openapi.yml
- filename: soax-analytics-api-openapi.yml
  format: yaml
  label: SOAX Analytics API
  slug: soax-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-analytics-api-openapi.yml
- filename: soax-api-keys-api-openapi.yml
  format: yaml
  label: SOAX API Keys API
  slug: soax-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-api-keys-api-openapi.yml
- filename: soax-firewall-api-openapi.yml
  format: yaml
  label: SOAX Firewall API
  slug: soax-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-firewall-api-openapi.yml
- filename: soax-locations-api-openapi.yml
  format: yaml
  label: SOAX Locations API
  slug: soax-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-locations-api-openapi.yml
- filename: soax-packages-api-openapi.yml
  format: yaml
  label: SOAX Packages API
  slug: soax-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-packages-api-openapi.yml
- filename: soax-stateful-sessions-api-openapi.yml
  format: yaml
  label: SOAX Stateful Sessions API
  slug: soax-stateful-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-stateful-sessions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soax.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 18 00:31:49 2027 GMT
  host: soax.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 21:47:32 2027 GMT
  host: partner.api.soax.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SOAX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SOAX, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SOAX
provider_slug: soax
slug: soax-domain-security
source_filename: soax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:31:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partner.api.soax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 21:47:32 2027 GMT\n  hsts: null\ndomains:\n- domain: soax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soax/security/soax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Proxy
- Web Scraping
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Data Extraction
- Anti-Bot Bypass
---
