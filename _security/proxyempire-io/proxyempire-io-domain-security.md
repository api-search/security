---
api_specs:
- filename: proxyempire-io-filters-api-openapi.yml
  format: yaml
  label: ProxyEmpire Filters API
  slug: proxyempire-io-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-filters-api-openapi.yml
- filename: proxyempire-io-isp-proxies-api-openapi.yml
  format: yaml
  label: ProxyEmpire ISP Proxies API
  slug: proxyempire-io-isp-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-isp-proxies-api-openapi.yml
- filename: proxyempire-io-proxies-api-openapi.yml
  format: yaml
  label: ProxyEmpire Proxies API
  slug: proxyempire-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-proxies-api-openapi.yml
- filename: proxyempire-io-sub-users-api-openapi.yml
  format: yaml
  label: ProxyEmpire Sub Users API
  slug: proxyempire-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-sub-users-api-openapi.yml
- filename: proxyempire-io-user-api-openapi.yml
  format: yaml
  label: ProxyEmpire User API
  slug: proxyempire-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: proxyempire.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 15:24:28 2027 GMT
  host: proxyempire.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProxyEmpire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProxyEmpire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ProxyEmpire
provider_slug: proxyempire-io
slug: proxyempire-io-domain-security
source_filename: proxyempire-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxyempire.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:24:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proxyempire.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxyempire-io/security/proxyempire-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Proxies
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Web Scraping
- MCP
---
