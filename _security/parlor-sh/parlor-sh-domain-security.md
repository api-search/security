---
api_specs:
- filename: parlor-sh-openapi-generated.yml
  format: yaml
  label: Parlor.sh API
  slug: parlor-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parlor-sh/openapi/_ae-authored/parlor-sh-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parlor.sh
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: acme-billing.example
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 04:22:36 2027 GMT
  host: parlor.sh
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: sandbox.acme-billing.example
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Parlor.sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parlor.sh, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Parlor.sh
provider_slug: parlor-sh
slug: parlor-sh-domain-security
source_filename: parlor-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parlor.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:22:36 2027 GMT\n  hsts: false\n- host: sandbox.acme-billing.example\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: parlor.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: acme-billing.example\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parlor-sh/security/parlor-sh-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Chat
- HTTP
- OpenAPI
- Privacy
---
