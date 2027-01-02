---
api_specs:
- filename: foss-public-alert-server-openapi.yaml
  format: yaml
  label: KDE API
  slug: kde-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foss-public-alert-server/openapi/foss-public-alert-server-openapi.yaml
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
  domain: kde.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 00:47:04 2027 GMT
  host: alerts.kde.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 09:39:02 2027 GMT
  host: api.kde.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FOSS Public Alert Server Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FOSS Public Alert Server, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FOSS Public Alert Server
provider_slug: foss-public-alert-server
slug: foss-public-alert-server-domain-security
source_filename: foss-public-alert-server-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alerts.kde.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:47:04 2027 GMT\n  hsts: null\n- host: api.kde.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:39:02 2027 GMT\n  hsts: false\ndomains:\n- domain: kde.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foss-public-alert-server/security/foss-public-alert-server-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Alert
- Open Source
- Monitoring
- Public
---
