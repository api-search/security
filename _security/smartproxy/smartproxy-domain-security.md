---
api_specs:
- filename: smartproxy-authentication-api-openapi.yml
  format: yaml
  label: Smartproxy Authentication API
  slug: smartproxy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartproxy/openapi/smartproxy-authentication-api-openapi.yml
- filename: smartproxy-endpoints-api-openapi.yml
  format: yaml
  label: Smartproxy Endpoints API
  slug: smartproxy-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartproxy/openapi/smartproxy-endpoints-api-openapi.yml
- filename: smartproxy-subscriptions-api-openapi.yml
  format: yaml
  label: Smartproxy Subscriptions API
  slug: smartproxy-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartproxy/openapi/smartproxy-subscriptions-api-openapi.yml
- filename: smartproxy-traffic-api-openapi.yml
  format: yaml
  label: Smartproxy Traffic API
  slug: smartproxy-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartproxy/openapi/smartproxy-traffic-api-openapi.yml
- filename: smartproxy-whitelisted-ips-api-openapi.yml
  format: yaml
  label: Smartproxy Whitelisted IPs API
  slug: smartproxy-whitelisted-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartproxy/openapi/smartproxy-whitelisted-ips-api-openapi.yml
- filename: smartproxy-subusers-api-openapi.yml
  format: yaml
  label: Smartproxy Subusers API
  slug: smartproxy-subusers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartproxy/openapi/smartproxy-subusers-api-openapi.yml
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
  domain: smartproxy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: decodo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 19 06:48:18 2027 GMT
  host: smartproxy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:18:01 2027 GMT
  host: api.decodo.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Smartproxy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartproxy, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Smartproxy
provider_slug: smartproxy
slug: smartproxy-domain-security
source_filename: smartproxy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartproxy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:48:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.decodo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:18:01 2027 GMT\n  hsts: null\ndomains:\n- domain: smartproxy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: decodo.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartproxy/security/smartproxy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Proxies
- Web Scraping
- Data Collection
- Residential Proxies
- Datacenter Proxies
- Mobile Proxies
- Network Infrastructure
---
