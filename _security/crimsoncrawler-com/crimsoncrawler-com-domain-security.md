---
api_specs:
- filename: crimsoncrawler-com-openapi-generated.yml
  format: yaml
  label: crimsoncrawler-com API
  slug: crimsoncrawler-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimsoncrawler-com/openapi/_ae-authored/crimsoncrawler-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crimsoncrawler.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 14:41:40 2027 GMT
  host: crimsoncrawler.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: crimsoncrawler-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for crimsoncrawler-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: crimsoncrawler-com
provider_slug: crimsoncrawler-com
slug: crimsoncrawler-com-domain-security
source_filename: crimsoncrawler-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crimsoncrawler.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 14:41:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crimsoncrawler.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crimsoncrawler-com/security/crimsoncrawler-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CVE
- Threat Intelligence
- Security
- Data API
---
