---
api_specs:
- filename: asterisk-org-openapi-generated.yml
  format: yaml
  label: Asterisk API
  slug: asterisk-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asterisk-org/openapi/_ae-authored/asterisk-org-openapi-generated.yml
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
  domain: asterisk.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 19:08:39 2027 GMT
  host: www.asterisk.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 12:40:48 2027 GMT
  host: docs.asterisk.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Asterisk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Asterisk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Asterisk
provider_slug: asterisk-org
slug: asterisk-org-domain-security
source_filename: asterisk-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asterisk.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:08:39 2027 GMT\n  hsts: null\n- host: docs.asterisk.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:40:48 2027 GMT\n  hsts: false\ndomains:\n- domain: asterisk.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asterisk-org/security/asterisk-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Communications
- Open Source
- Telephony
- VoIP
- Community
---
