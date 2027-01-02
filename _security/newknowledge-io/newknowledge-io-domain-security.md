---
api_specs:
- filename: newknowledge-io-openapi-generated.yml
  format: yaml
  label: Yonder API
  slug: newknowledge-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newknowledge-io/openapi/_ae-authored/newknowledge-io-openapi-generated.yml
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
  domain: yonderlabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 10:23:27 2027 GMT
  host: yonderlabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 09:49:34 2027 GMT
  host: api-docs.yonderlabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 09:18:47 2027 GMT
  host: api.yonderlabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yonder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yonder, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Yonder
provider_slug: newknowledge-io
slug: newknowledge-io-domain-security
source_filename: newknowledge-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yonderlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:23:27 2027 GMT\n  hsts: false\n- host: api-docs.yonderlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:49:34 2027 GMT\n  hsts: false\n- host: api.yonderlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 09:18:47 2027 GMT\n  hsts: null\ndomains:\n- domain: yonderlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newknowledge-io/security/newknowledge-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Disinformation
- Research
- Artificial Intelligence
- Austin
---
