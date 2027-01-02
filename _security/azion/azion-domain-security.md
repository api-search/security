---
api_specs:
- filename: azion-api-openapi.json
  format: json
  label: azion-api API
  slug: azion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azion/openapi/_original/azion-api-openapi.json
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "globalsign.com"
  - 0 iodef "mailto:noc@azion.com"
  - 0 issue "amazon.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azion.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Jan 17 21:51:10 2027 GMT
  host: www.azion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 21:51:10 2027 GMT
  host: api.azion.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 21:51:10 2027 GMT
  host: azion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Azion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Azion
provider_slug: azion
slug: azion-domain-security
source_filename: azion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.azion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.azion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:51:10 2027 GMT\n  hsts: false\n- host: azion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: azion.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 iodef \"mailto:noc@azion.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 7\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/azion/security/azion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Edge Computing
- Serverless
- Artificial Intelligence
- Cloud Infrastructure
- Platform
---
