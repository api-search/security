---
api_specs:
- filename: slb-openapi-generated.yml
  format: yaml
  label: SLB API
  slug: slb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slb/openapi/_ae-authored/slb-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:pki-admin-manager@slb.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slb.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  2 13:28:54 2027 GMT
  host: developer.slb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 09:09:18 2027 GMT
  host: csi.slb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SLB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SLB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SLB
provider_slug: slb
slug: slb-domain-security
source_filename: slb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.slb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 13:28:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: csi.slb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 09:09:18 2027 GMT\n  hsts: null\ndomains:\n- domain: slb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:pki-admin-manager@slb.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/slb/security/slb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Oilfield Services
- Engineering
---
