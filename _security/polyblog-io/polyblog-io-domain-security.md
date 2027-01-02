---
api_specs:
- filename: polyblog-io-articles-api-openapi.yml
  format: yaml
  label: Polyblog Articles API
  slug: polyblog-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-articles-api-openapi.yml
- filename: polyblog-io-blogs-api-openapi.yml
  format: yaml
  label: Polyblog Blogs API
  slug: polyblog-io-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-blogs-api-openapi.yml
- filename: polyblog-io-topics-api-openapi.yml
  format: yaml
  label: Polyblog Topics API
  slug: polyblog-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-topics-api-openapi.yml
- filename: polyblog-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Polyblog Webhook subscriptions API
  slug: polyblog-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polyblog.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: polyblog.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.polyblog.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: api.polyblog.io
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
name: Polyblog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polyblog, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Polyblog
provider_slug: polyblog-io
slug: polyblog-io-domain-security
source_filename: polyblog-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polyblog.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\n- host: www.polyblog.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\n- host: api.polyblog.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: polyblog.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polyblog-io/security/polyblog-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Multilingual
- Publishing
- Blog
- Software-as-a-Service
---
