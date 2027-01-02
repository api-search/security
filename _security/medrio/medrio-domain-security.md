---
api_specs:
- filename: swagger.json
  format: json
  label: Medrio Studies API
  slug: medrio-studies-api
  spec_type: OpenAPI
  url: https://connectapi.medrio.com/swagger/v1/swagger.json
- filename: swagger.json
  format: json
  label: Medrio Subjects API
  slug: medrio-subjects-api
  spec_type: OpenAPI
  url: https://connectapi.medrio.com/swagger/v1/swagger.json
- filename: swagger.json
  format: json
  label: Medrio Data Entry API
  slug: medrio-data-entry-api
  spec_type: OpenAPI
  url: https://connectapi.medrio.com/swagger/v1/swagger.json
- filename: swagger.json
  format: json
  label: Medrio Users and Memberships API
  slug: medrio-users-memberships-api
  spec_type: OpenAPI
  url: https://connectapi.medrio.com/swagger/v1/swagger.json
- filename: swagger.json
  format: json
  label: Medrio Subscriptions API
  slug: medrio-subscriptions-api
  spec_type: OpenAPI
  url: https://connectapi.medrio.com/swagger/v1/swagger.json
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: medrio.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 19 18:53:55 2027 GMT
  host: medrio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: connectapi.medrio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: esource.medrio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Medrio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medrio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Medrio
provider_slug: medrio
slug: medrio-domain-security
source_filename: medrio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medrio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:53:55 2027 GMT\n  hsts: false\n- host: connectapi.medrio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\n- host: esource.medrio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: medrio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medrio/security/medrio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Clinical Trials
- Electronic Data Capture
- EDC
- E Clinical
- ePRO
- eCOA
- Clinical Data
- Life Sciences
- Healthcare
---
