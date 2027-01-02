---
api_specs:
- filename: ip-api-io-advanced-email-validation-api-api-openapi.yml
  format: yaml
  label: IP-API.io Advanced Email Validation API
  slug: ip-api-io-advanced-email-validation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-advanced-email-validation-api-api-openapi.yml
- filename: ip-api-io-asn-api-openapi.yml
  format: yaml
  label: IP-API.io Asn API
  slug: ip-api-io-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-asn-api-openapi.yml
- filename: ip-api-io-asn-lookup-api-api-openapi.yml
  format: yaml
  label: IP-API.io ASN Lookup API
  slug: ip-api-io-asn-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-asn-lookup-api-api-openapi.yml
- filename: ip-api-io-dns-lookup-api-api-openapi.yml
  format: yaml
  label: IP-API.io DNS Lookup API
  slug: ip-api-io-dns-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-dns-lookup-api-api-openapi.yml
- filename: ip-api-io-domain-analysis-api-openapi.yml
  format: yaml
  label: IP-API.io Domain Analysis API
  slug: ip-api-io-domain-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-domain-analysis-api-openapi.yml
- filename: ip-api-io-email-api-openapi.yml
  format: yaml
  label: IP-API.io Email API
  slug: ip-api-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-email-api-openapi.yml
- filename: ip-api-io-email-validation-api-api-openapi.yml
  format: yaml
  label: IP-API.io Email Validation API
  slug: ip-api-io-email-validation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-email-validation-api-api-openapi.yml
- filename: ip-api-io-ip-api-openapi.yml
  format: yaml
  label: IP-API.io Ip API
  slug: ip-api-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-ip-api-openapi.yml
- filename: ip-api-io-ip-geolocation-security-api-api-openapi.yml
  format: yaml
  label: IP-API.io IP Geolocation & Security API
  slug: ip-api-io-ip-geolocation-security-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-ip-geolocation-security-api-api-openapi.yml
- filename: ip-api-io-ip-reputation-api-api-openapi.yml
  format: yaml
  label: IP-API.io IP Reputation API
  slug: ip-api-io-ip-reputation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-ip-reputation-api-api-openapi.yml
- filename: ip-api-io-rate-limit-information-api-api-openapi.yml
  format: yaml
  label: IP-API.io Rate Limit Information API
  slug: ip-api-io-rate-limit-information-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-rate-limit-information-api-api-openapi.yml
- filename: ip-api-io-risk-score-api-api-openapi.yml
  format: yaml
  label: IP-API.io Risk Score API
  slug: ip-api-io-risk-score-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-risk-score-api-api-openapi.yml
- filename: ip-api-io-risk-score-api-openapi.yml
  format: yaml
  label: IP-API.io Risk Score API
  slug: ip-api-io-risk-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-risk-score-api-openapi.yml
- filename: ip-api-io-tor-detection-api-api-openapi.yml
  format: yaml
  label: IP-API.io Tor Detection API
  slug: ip-api-io-tor-detection-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-tor-detection-api-api-openapi.yml
- filename: ip-api-io-usage-api-openapi.yml
  format: yaml
  label: IP-API.io Usage API
  slug: ip-api-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-usage-api-openapi.yml
- filename: ip-api-io-usage-statistics-api-openapi.yml
  format: yaml
  label: IP-API.io Usage Statistics API
  slug: ip-api-io-usage-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-usage-statistics-api-openapi.yml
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
  domain: ip-api.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
hosts:
- cert_expires: Feb 13 18:31:03 2027 GMT
  host: ip-api.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IP-API.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IP-API.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IP-API.io
provider_slug: ip-api-io
slug: ip-api-io-domain-security
source_filename: ip-api-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ip-api.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:31:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ip-api.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ip-api-io/security/ip-api-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IP Geolocation
- VPN Detection
- Email Verification
- Security
---
