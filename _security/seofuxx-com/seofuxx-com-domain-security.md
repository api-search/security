---
api_specs:
- filename: seofuxx-com-openapi-generated.yml
  format: yaml
  label: SEOFuxx API
  slug: seofuxx-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seofuxx-com/openapi/_ae-authored/seofuxx-com-openapi-generated.yml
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
  domain: seofuxx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 08:57:14 2027 GMT
  host: seofuxx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 08:57:14 2027 GMT
  host: www.seofuxx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SEOFuxx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEOFuxx, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SEOFuxx
provider_slug: seofuxx-com
slug: seofuxx-com-domain-security
source_filename: seofuxx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seofuxx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:57:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.seofuxx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:57:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: seofuxx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seofuxx-com/security/seofuxx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Artificial Intelligence
- Marketing
- Analytics
- Software-as-a-Service
- Company
---
