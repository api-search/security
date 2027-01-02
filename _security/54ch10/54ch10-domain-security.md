---
api_specs:
- filename: 54ch10-brief-api-openapi.yml
  format: yaml
  label: 54ch10 Brief API
  slug: 54ch10-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-brief-api-openapi.yml
- filename: 54ch10-health-api-openapi.yml
  format: yaml
  label: 54ch10 Health API
  slug: 54ch10-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-health-api-openapi.yml
- filename: 54ch10-well-known-api-openapi.yml
  format: yaml
  label: 54ch10 .well Known API
  slug: 54ch10-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-well-known-api-openapi.yml
- filename: 54ch10-dns-api-openapi.yml
  format: yaml
  label: 54ch10 DNS API
  slug: 54ch10-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-dns-api-openapi.yml
- filename: 54ch10-domain-api-openapi.yml
  format: yaml
  label: 54ch10 Domain API
  slug: 54ch10-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-domain-api-openapi.yml
- filename: 54ch10-encode-api-openapi.yml
  format: yaml
  label: 54ch10 Encode API
  slug: 54ch10-encode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-encode-api-openapi.yml
- filename: 54ch10-feedback-api-openapi.yml
  format: yaml
  label: 54ch10 Feedback API
  slug: 54ch10-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-feedback-api-openapi.yml
- filename: 54ch10-fetch-api-openapi.yml
  format: yaml
  label: 54ch10 Fetch API
  slug: 54ch10-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-fetch-api-openapi.yml
- filename: 54ch10-hash-api-openapi.yml
  format: yaml
  label: 54ch10 Hash API
  slug: 54ch10-hash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-hash-api-openapi.yml
- filename: 54ch10-normalize-url-api-openapi.yml
  format: yaml
  label: 54ch10 Normalize Url API
  slug: 54ch10-normalize-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-normalize-url-api-openapi.yml
- filename: 54ch10-open-api-openapi.yml
  format: yaml
  label: 54ch10 Open API
  slug: 54ch10-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-open-api-openapi.yml
- filename: 54ch10-paste-api-openapi.yml
  format: yaml
  label: 54ch10 Paste API
  slug: 54ch10-paste-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-paste-api-openapi.yml
- filename: 54ch10-stack-api-openapi.yml
  format: yaml
  label: 54ch10 Stack API
  slug: 54ch10-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-stack-api-openapi.yml
- filename: 54ch10-stats-api-openapi.yml
  format: yaml
  label: 54ch10 Stats API
  slug: 54ch10-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-stats-api-openapi.yml
- filename: 54ch10-tls-api-openapi.yml
  format: yaml
  label: 54ch10 Tls API
  slug: 54ch10-tls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-tls-api-openapi.yml
- filename: 54ch10-whois-api-openapi.yml
  format: yaml
  label: 54ch10 Whois API
  slug: 54ch10-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/54ch10/openapi/54ch10-whois-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 54ch10.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 15:57:12 2027 GMT
  host: 54ch10.uk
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 54ch10 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 54ch10, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 54ch10
provider_slug: 54ch10
slug: 54ch10-domain-security
source_filename: 54ch10-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 54ch10.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:57:12 2027 GMT\n  hsts: null\ndomains:\n- domain: 54ch10.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/54ch10/security/54ch10-domain-security.yml
summary_line: TLSv1.3
tags:
- Wallet Risk
- Phishing
- Scam Detection
- url reputation
- x402
---
