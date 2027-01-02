---
api_specs:
- filename: feedhive-com-openapi-generated.yml
  format: yaml
  label: FeedHive API
  slug: feedhive-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedhive-com/openapi/_ae-authored/feedhive-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: feedhive.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 02:57:27 2027 GMT
  host: feedhive.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 02:57:27 2027 GMT
  host: docs.feedhive.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 02:57:27 2027 GMT
  host: api.feedhive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FeedHive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeedHive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: FeedHive
provider_slug: feedhive-com
slug: feedhive-com-domain-security
source_filename: feedhive-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedhive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:57:27 2027 GMT\n  hsts: false\n- host: docs.feedhive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:57:27 2027 GMT\n  hsts: false\n- host: api.feedhive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:57:27 2027 GMT\n  hsts: null\ndomains:\n- domain: feedhive.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedhive-com/security/feedhive-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Social Media
- Artificial Intelligence
- Automation
- Marketing
- Software-as-a-Service
---
