---
api_specs:
- filename: fixatia-com-openapi-generated.yml
  format: yaml
  label: Fixatia API
  slug: fixatia-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixatia-com/openapi/_ae-authored/fixatia-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fixatia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 21:34:39 2027 GMT
  host: fixatia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 14:05:13 2027 GMT
  host: mcp.fixatia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fixatia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fixatia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fixatia
provider_slug: fixatia-com
slug: fixatia-com-domain-security
source_filename: fixatia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fixatia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:34:39 2027 GMT\n  hsts: null\n- host: mcp.fixatia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:05:13 2027 GMT\n  hsts: null\ndomains:\n- domain: fixatia.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fixatia-com/security/fixatia-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Real Estate
- Investment
- Green Renovation
- European Market
- Property Auctions
---
