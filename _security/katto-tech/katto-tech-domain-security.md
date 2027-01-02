---
api_specs:
- filename: katto-tech-brand-kit-api-openapi.yml
  format: yaml
  label: Katto Brand Kit API
  slug: katto-tech-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-brand-kit-api-openapi.yml
- filename: katto-tech-connections-api-openapi.yml
  format: yaml
  label: Katto Connections API
  slug: katto-tech-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-connections-api-openapi.yml
- filename: katto-tech-jobs-api-openapi.yml
  format: yaml
  label: Katto Jobs API
  slug: katto-tech-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-jobs-api-openapi.yml
- filename: katto-tech-me-api-openapi.yml
  format: yaml
  label: Katto Me API
  slug: katto-tech-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-me-api-openapi.yml
- filename: katto-tech-scheduled-posts-api-openapi.yml
  format: yaml
  label: Katto Scheduled Posts API
  slug: katto-tech-scheduled-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-scheduled-posts-api-openapi.yml
- filename: katto-tech-uploads-api-openapi.yml
  format: yaml
  label: Katto Uploads API
  slug: katto-tech-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-uploads-api-openapi.yml
- filename: katto-tech-usage-api-openapi.yml
  format: yaml
  label: Katto Usage API
  slug: katto-tech-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-usage-api-openapi.yml
- filename: katto-tech-webhook-api-openapi.yml
  format: yaml
  label: Katto Webhook API
  slug: katto-tech-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: katto.tech
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 08:02:09 2027 GMT
  host: katto.tech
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Katto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Katto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Katto
provider_slug: katto-tech
slug: katto-tech-domain-security
source_filename: katto-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: katto.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:02:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: katto.tech\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/katto-tech/security/katto-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Video
- Clip
- Social Media
- Software-as-a-Service
---
