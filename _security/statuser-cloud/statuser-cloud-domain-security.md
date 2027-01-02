---
api_specs:
- filename: statuser-cloud-openapi-generated.yml
  format: yaml
  label: Statuser API
  slug: statuser-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statuser-cloud/openapi/_ae-authored/statuser-cloud-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: statuser.cloud
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 09:39:18 2027 GMT
  host: statuser.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 27 16:49:24 2027 GMT
  host: api.statuser.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Statuser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statuser, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Statuser
provider_slug: statuser-cloud
slug: statuser-cloud-domain-security
source_filename: statuser-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statuser.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  8 09:39:18 2027 GMT\n  hsts: false\n- host: api.statuser.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 16:49:24 2027 GMT\n  hsts: false\ndomains:\n- domain: statuser.cloud\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statuser-cloud/security/statuser-cloud-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Company
- Monitoring
- Uptime
- Alerts
- Software-as-a-Service
---
