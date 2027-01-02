---
api_specs:
- filename: brandextractor-io-openapi-generated.yml
  format: yaml
  label: Brand Extractor API
  slug: brand-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandextractor-io/openapi/_ae-authored/brandextractor-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brandextractor.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 00:11:15 2027 GMT
  host: brandextractor.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brand Extractor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brand Extractor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Brand Extractor
provider_slug: brandextractor-io
slug: brandextractor-io-domain-security
source_filename: brandextractor-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brandextractor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brandextractor.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandextractor-io/security/brandextractor-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Branding
- Brand Identity
- Marketing
- Artificial Intelligence
- MCP
- Web Extraction
---
