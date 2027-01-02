---
api_specs:
- filename: serpmantics-com-account-api-openapi.yml
  format: yaml
  label: SERPmantics Account API
  slug: serpmantics-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-account-api-openapi.yml
- filename: serpmantics-com-admin-api-openapi.yml
  format: yaml
  label: SERPmantics Admin API
  slug: serpmantics-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-admin-api-openapi.yml
- filename: serpmantics-com-credits-api-openapi.yml
  format: yaml
  label: SERPmantics Credits API
  slug: serpmantics-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-credits-api-openapi.yml
- filename: serpmantics-com-free-tools-api-openapi.yml
  format: yaml
  label: SERPmantics Free tools API
  slug: serpmantics-com-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-free-tools-api-openapi.yml
- filename: serpmantics-com-guide-api-openapi.yml
  format: yaml
  label: SERPmantics Guide API
  slug: serpmantics-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-guide-api-openapi.yml
- filename: serpmantics-com-in-guide-features-api-openapi.yml
  format: yaml
  label: SERPmantics In-guide features API
  slug: serpmantics-com-in-guide-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-in-guide-features-api-openapi.yml
- filename: serpmantics-com-intent-api-openapi.yml
  format: yaml
  label: SERPmantics Intent API
  slug: serpmantics-com-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-intent-api-openapi.yml
- filename: serpmantics-com-internal-links-api-openapi.yml
  format: yaml
  label: SERPmantics Internal Links API
  slug: serpmantics-com-internal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-internal-links-api-openapi.yml
- filename: serpmantics-com-meta-api-openapi.yml
  format: yaml
  label: SERPmantics Meta API
  slug: serpmantics-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-meta-api-openapi.yml
- filename: serpmantics-com-outline-api-openapi.yml
  format: yaml
  label: SERPmantics Outline API
  slug: serpmantics-com-outline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-outline-api-openapi.yml
- filename: serpmantics-com-usage-api-openapi.yml
  format: yaml
  label: SERPmantics Usage API
  slug: serpmantics-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpmantics-com/openapi/serpmantics-com-usage-api-openapi.yml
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
  domain: serpmantics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 09:16:31 2027 GMT
  host: serpmantics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 06:39:25 2027 GMT
  host: app.serpmantics.com
  hsts: true
  hsts_max_age: 63072000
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
name: SERPmantics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SERPmantics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SERPmantics
provider_slug: serpmantics-com
slug: serpmantics-com-domain-security
source_filename: serpmantics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serpmantics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:16:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.serpmantics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:39:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: serpmantics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serpmantics-com/security/serpmantics-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Artificial Intelligence
- Content Optimization
- Marketing Tools
- Software-as-a-Service
---
