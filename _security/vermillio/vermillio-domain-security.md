---
api_specs:
- filename: vermillio-openapi-generated.yml
  format: yaml
  label: Vermillio API
  slug: vermillio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermillio/openapi/_ae-authored/vermillio-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vermill.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 16:12:37 2027 GMT
  host: vermill.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vermillio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vermillio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vermillio
provider_slug: vermillio
slug: vermillio-domain-security
source_filename: vermillio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vermill.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 16:12:37 2027 GMT\n  hsts: false\ndomains:\n- domain: vermill.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vermillio/security/vermillio-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- TrustLayer
- Intellectual Property
- Content Protection
---
