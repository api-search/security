---
api_specs:
- filename: timill-com-openapi-generated.yml
  format: yaml
  label: Timill API
  slug: timill-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timill-com/openapi/_ae-authored/timill-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: timill.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: your-domain.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 02:23:01 2027 GMT
  host: timill.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 19:15:08 2027 GMT
  host: docs.timill.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 11:38:45 2027 GMT
  host: your-domain.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Timill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Timill, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Timill
provider_slug: timill-com
slug: timill-com-domain-security
source_filename: timill-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timill.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:23:01 2027 GMT\n  hsts: false\n- host: docs.timill.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:15:08 2027 GMT\n  hsts: false\n- host: your-domain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 11:38:45 2027 GMT\n  hsts: false\ndomains:\n- domain: timill.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-domain.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timill-com/security/timill-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Work Management
- Manufacturing
- Field Service Management
- Engineering
- Professional Services
---
