---
api_specs:
- filename: zetcom-openapi-generated.yml
  format: yaml
  label: zetcom Informatikdienstleistungs AG API
  slug: zetcom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetcom/openapi/_ae-authored/zetcom-openapi-generated.yml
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
  domain: zetcom.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb 28 10:07:53 2027 GMT
  host: zetcom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:52:01 2027 GMT
  host: docs.zetcom.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: zetcom Informatikdienstleistungs AG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for zetcom Informatikdienstleistungs AG, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: zetcom Informatikdienstleistungs AG
provider_slug: zetcom
slug: zetcom-domain-security
source_filename: zetcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zetcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 10:07:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.zetcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:52:01 2027 GMT\n  hsts: false\ndomains:\n- domain: zetcom.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zetcom/security/zetcom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collection Management
- Museum Software
---
