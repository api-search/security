---
api_specs:
- filename: dns-coffee-auth-api-openapi.yml
  format: yaml
  label: DNS Coffee Auth API
  slug: dns-coffee-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-auth-api-openapi.yml
- filename: dns-coffee-dnssec-api-openapi.yml
  format: yaml
  label: DNS Coffee Dnssec API
  slug: dns-coffee-dnssec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-dnssec-api-openapi.yml
- filename: dns-coffee-domains-api-openapi.yml
  format: yaml
  label: DNS Coffee Domains API
  slug: dns-coffee-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-domains-api-openapi.yml
- filename: dns-coffee-feeds-api-openapi.yml
  format: yaml
  label: DNS Coffee Feeds API
  slug: dns-coffee-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-feeds-api-openapi.yml
- filename: dns-coffee-ips-api-openapi.yml
  format: yaml
  label: DNS Coffee Ips API
  slug: dns-coffee-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-ips-api-openapi.yml
- filename: dns-coffee-nameservers-api-openapi.yml
  format: yaml
  label: DNS Coffee Nameservers API
  slug: dns-coffee-nameservers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-nameservers-api-openapi.yml
- filename: dns-coffee-records-api-openapi.yml
  format: yaml
  label: DNS Coffee Records API
  slug: dns-coffee-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-records-api-openapi.yml
- filename: dns-coffee-search-api-openapi.yml
  format: yaml
  label: DNS Coffee Search API
  slug: dns-coffee-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-search-api-openapi.yml
- filename: dns-coffee-stats-api-openapi.yml
  format: yaml
  label: DNS Coffee Stats API
  slug: dns-coffee-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-stats-api-openapi.yml
- filename: dns-coffee-trends-api-openapi.yml
  format: yaml
  label: DNS Coffee Trends API
  slug: dns-coffee-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-trends-api-openapi.yml
- filename: dns-coffee-zones-api-openapi.yml
  format: yaml
  label: DNS Coffee Zones API
  slug: dns-coffee-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dns-coffee/openapi/dns-coffee-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dns.coffee
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 21:11:03 2027 GMT
  host: dns.coffee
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
- cert_expires: Mar  1 21:11:03 2027 GMT
  host: api.dns.coffee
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DNS Coffee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DNS Coffee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: DNS Coffee
provider_slug: dns-coffee
slug: dns-coffee-domain-security
source_filename: dns-coffee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dns.coffee\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 21:11:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dns.coffee\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 21:11:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dns.coffee\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dns-coffee/security/dns-coffee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DNS
- Domain Names
- Domains
- Zone Files
- Nameservers
- Research
---
