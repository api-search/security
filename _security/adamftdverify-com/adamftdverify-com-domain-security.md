---
api_specs:
- filename: adamftdverify-com-openapi-generated.yml
  format: yaml
  label: ADAMftd Verify API
  slug: adamftd-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adamftdverify-com/openapi/_ae-authored/adamftdverify-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adamftdverify.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 11:20:07 2027 GMT
  host: adamftdverify.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ADAMftd Verify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ADAMftd Verify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ADAMftd Verify
provider_slug: adamftdverify-com
slug: adamftdverify-com-domain-security
source_filename: adamftdverify-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adamftdverify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:20:07 2027 GMT\n  hsts: false\ndomains:\n- domain: adamftdverify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adamftdverify-com/security/adamftdverify-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Trade Compliance
- Sanctions Screening
- Tariffs
- HS Codes
- Customs
- Shipping
- Supply Chain
- Know Your Business
---
