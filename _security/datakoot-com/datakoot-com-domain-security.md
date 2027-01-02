---
api_specs:
- filename: datakoot-com-base-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Base Intel API
  slug: datakoot-com-base-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-base-intel-api-openapi.yml
- filename: datakoot-com-domain-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Domain Intel API
  slug: datakoot-com-domain-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-domain-intel-api-openapi.yml
- filename: datakoot-com-economy-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Economy Intel API
  slug: datakoot-com-economy-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-economy-intel-api-openapi.yml
- filename: datakoot-com-filings-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Filings Intel API
  slug: datakoot-com-filings-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-filings-intel-api-openapi.yml
- filename: datakoot-com-koot-api-openapi.yml
  format: yaml
  label: datakoot-com Koot API
  slug: datakoot-com-koot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-koot-api-openapi.yml
- filename: datakoot-com-market-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Market Intel API
  slug: datakoot-com-market-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-market-intel-api-openapi.yml
- filename: datakoot-com-package-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Package Intel API
  slug: datakoot-com-package-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-package-intel-api-openapi.yml
- filename: datakoot-com-regulatory-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Regulatory Intel API
  slug: datakoot-com-regulatory-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-regulatory-intel-api-openapi.yml
- filename: datakoot-com-security-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Security Intel API
  slug: datakoot-com-security-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-security-intel-api-openapi.yml
- filename: datakoot-com-weather-geo-api-openapi.yml
  format: yaml
  label: datakoot-com Weather & Geo API
  slug: datakoot-com-weather-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-weather-geo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datakoot.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 14:27:00 2027 GMT
  host: datakoot.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 17 01:02:56 2027 GMT
  host: x402.datakoot.com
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
name: datakoot-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for datakoot-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: datakoot-com
provider_slug: datakoot-com
slug: datakoot-com-domain-security
source_filename: datakoot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datakoot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:27:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: x402.datakoot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:02:56 2027 GMT\n  hsts: null\ndomains:\n- domain: datakoot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datakoot-com/security/datakoot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Artificial Intelligence
- Real-Time
- MCP
- Security
---
