---
api_specs:
- filename: gifsnap-com-gifs-api-openapi.yml
  format: yaml
  label: Rowix Gifs API
  slug: gifsnap-com-gifs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gifsnap-com/openapi/gifsnap-com-gifs-api-openapi.yml
- filename: gifsnap-com-recommendations-api-openapi.yml
  format: yaml
  label: Rowix Recommendations API
  slug: gifsnap-com-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gifsnap-com/openapi/gifsnap-com-recommendations-api-openapi.yml
- filename: gifsnap-com-stickers-api-openapi.yml
  format: yaml
  label: Rowix Stickers API
  slug: gifsnap-com-stickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gifsnap-com/openapi/gifsnap-com-stickers-api-openapi.yml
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
  domain: gifsnap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 02:09:56 2027 GMT
  host: gifsnap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rowix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rowix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rowix
provider_slug: gifsnap-com
slug: gifsnap-com-domain-security
source_filename: gifsnap-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gifsnap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:09:56 2027 GMT\n  hsts: false\ndomains:\n- domain: gifsnap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gifsnap-com/security/gifsnap-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- GIF Search
- GIF Maker
- Mobile App
- Keyboard
---
