---
api_specs:
- filename: threatcluster-io-api-openapi.json
  format: json
  label: ThreatCluster Public API API
  slug: threatcluster-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatcluster-io/openapi/_original/threatcluster-io-api-openapi.json
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: threatcluster.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 21 05:21:58 2027 GMT
  host: threatcluster.io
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
name: ThreatCluster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThreatCluster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThreatCluster
provider_slug: threatcluster-io
slug: threatcluster-io-domain-security
source_filename: threatcluster-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: threatcluster.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 05:21:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: threatcluster.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/threatcluster-io/security/threatcluster-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Threat Intelligence
- Security
- Data Feed
- Cybersecurity
---
