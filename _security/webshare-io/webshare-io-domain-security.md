---
api_specs:
- filename: webshare-io-openapi-generated.yml
  format: yaml
  label: Webshare API
  slug: webshare-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webshare-io/openapi/_ae-authored/webshare-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: webshare.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 22 07:47:42 2027 GMT
  host: webshare.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 18:50:53 2027 GMT
  host: apidocs.webshare.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 18:50:53 2027 GMT
  host: proxy.webshare.io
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
name: Webshare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webshare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Webshare
provider_slug: webshare-io
slug: webshare-io-domain-security
source_filename: webshare-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webshare.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:47:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.webshare.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:50:53 2027 GMT\n  hsts: false\n- host: proxy.webshare.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:50:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webshare.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/webshare-io/security/webshare-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Proxy
- Data Collection
- Software-as-a-Service
---
