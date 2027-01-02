---
api_specs:
- filename: completedns-dns-history-api-openapi.yml
  format: yaml
  label: CompleteDNS DNS History API
  slug: completedns-dns-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/completedns/openapi/completedns-dns-history-api-openapi.yml
- filename: completedns-ns-history-api-openapi.yml
  format: yaml
  label: CompleteDNS NS History API
  slug: completedns-ns-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/completedns/openapi/completedns-ns-history-api-openapi.yml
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
  domain: completedns.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 18:23:56 2027 GMT
  host: www.completedns.com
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
- cert_expires: Feb 28 18:23:56 2027 GMT
  host: completedns.com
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
- cert_expires: Feb 28 18:23:56 2027 GMT
  host: api.completedns.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CompleteDNS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CompleteDNS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CompleteDNS
provider_slug: completedns
slug: completedns-domain-security
source_filename: completedns-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.completedns.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:23:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: completedns.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:23:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.completedns.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:23:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: completedns.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/completedns/security/completedns-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DNS
- DNS History
- Domain Intelligence
- Domains
- Nameservers
- Threat Intelligence
---
