---
api_specs:
- filename: snapshot-site-com-openapi-generated.yml
  format: yaml
  label: snapshot-site-com API
  slug: snapshot-site-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapshot-site-com/openapi/_ae-authored/snapshot-site-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: snapshot-site.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb 26 02:05:59 2027 GMT
  host: snapshot-site.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 11:41:14 2027 GMT
  host: api.prod.ss.snapshot-site.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: snapshot-site-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for snapshot-site-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: snapshot-site-com
provider_slug: snapshot-site-com
slug: snapshot-site-com-domain-security
source_filename: snapshot-site-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapshot-site.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prod.ss.snapshot-site.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:41:14 2027 GMT\n  hsts: null\ndomains:\n- domain: snapshot-site.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapshot-site-com/security/snapshot-site-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Screenshots
- Artificial Intelligence
- Monitoring
---
