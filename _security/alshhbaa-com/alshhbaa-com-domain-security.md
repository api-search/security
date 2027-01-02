---
api_specs:
- filename: alshhbaa-com-auth-api-openapi.yml
  format: yaml
  label: النحاسيات الشهباء Auth API
  slug: alshhbaa-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alshhbaa-com/openapi/alshhbaa-com-auth-api-openapi.yml
- filename: alshhbaa-com-consultations-api-openapi.yml
  format: yaml
  label: النحاسيات الشهباء Consultations API
  slug: alshhbaa-com-consultations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alshhbaa-com/openapi/alshhbaa-com-consultations-api-openapi.yml
- filename: alshhbaa-com-discovery-api-openapi.yml
  format: yaml
  label: النحاسيات الشهباء Discovery API
  slug: alshhbaa-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alshhbaa-com/openapi/alshhbaa-com-discovery-api-openapi.yml
- filename: alshhbaa-com-projects-api-openapi.yml
  format: yaml
  label: النحاسيات الشهباء Projects API
  slug: alshhbaa-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alshhbaa-com/openapi/alshhbaa-com-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - a2a
      target: alshhbaa.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: alshhbaa.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 13 19:34:28 2027 GMT
  host: alshhbaa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: النحاسيات الشهباء Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for النحاسيات الشهباء, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: النحاسيات الشهباء
provider_slug: alshhbaa-com
slug: alshhbaa-com-domain-security
source_filename: alshhbaa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alshhbaa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:34:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alshhbaa.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: alshhbaa.com\n      alpn:\n      - a2a\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/alshhbaa-com/security/alshhbaa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Lighting
- Chandeliers
- Saudi Arabia
- Luxury
- Manufacturing
- Company
---
