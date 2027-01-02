---
api_specs:
- filename: nanobaselabs-com-account-api-openapi.yml
  format: yaml
  label: NanoBase™ Account API
  slug: nanobaselabs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-account-api-openapi.yml
- filename: nanobaselabs-com-ai-api-openapi.yml
  format: yaml
  label: NanoBase™ AI API
  slug: nanobaselabs-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-ai-api-openapi.yml
- filename: nanobaselabs-com-changelog-api-openapi.yml
  format: yaml
  label: NanoBase™ Changelog API
  slug: nanobaselabs-com-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-changelog-api-openapi.yml
- filename: nanobaselabs-com-check-api-openapi.yml
  format: yaml
  label: NanoBase™ Check API
  slug: nanobaselabs-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-check-api-openapi.yml
- filename: nanobaselabs-com-inci-api-openapi.yml
  format: yaml
  label: NanoBase™ Inci API
  slug: nanobaselabs-com-inci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-inci-api-openapi.yml
- filename: nanobaselabs-com-ingredients-api-openapi.yml
  format: yaml
  label: NanoBase™ Ingredients API
  slug: nanobaselabs-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-ingredients-api-openapi.yml
- filename: nanobaselabs-com-lib-api-openapi.yml
  format: yaml
  label: NanoBase™ Lib API
  slug: nanobaselabs-com-lib-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-lib-api-openapi.yml
- filename: nanobaselabs-com-terms-api-openapi.yml
  format: yaml
  label: NanoBase™ Terms API
  slug: nanobaselabs-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-terms-api-openapi.yml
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
  domain: nanobaselabs.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 21:23:29 2027 GMT
  host: nanobaselabs.com
  hsts: true
  hsts_max_age: 15768000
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
- cert_expires: Mar  3 14:20:58 2027 GMT
  host: api.nanobaselabs.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NanoBase™ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NanoBase™, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NanoBase™
provider_slug: nanobaselabs-com
slug: nanobaselabs-com-domain-security
source_filename: nanobaselabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nanobaselabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:23:29 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.nanobaselabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 14:20:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nanobaselabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nanobaselabs-com/security/nanobaselabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cosmetics
- Nanoscience
- Research
- Manufacturing
- Beauty
---
