---
api_specs:
- filename: greif-wp-json-discovery.json
  format: json
  label: Greif Website (WordPress REST)
  slug: greif-com-website-wordpress-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greif/openapi/greif-wp-json-discovery.json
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
  domain: greif.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - docusign
  - microsoft
  - openai
hosts:
- cert_expires: Mar 10 23:54:55 2027 GMT
  host: www.greif.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Greif Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greif, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Greif
provider_slug: greif
slug: greif-domain-security
source_filename: greif-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.greif.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:54:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: greif.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greif/security/greif-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Packaging
- Industrial
- Manufacturing
- Sustainability
- Fortune 1000
---
