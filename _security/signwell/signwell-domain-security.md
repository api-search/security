---
api_specs:
- filename: signwell-api-application-api-openapi.yml
  format: yaml
  label: SignWell API Application API
  slug: signwell-api-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-api-application-api-openapi.yml
- filename: signwell-bulk-send-api-openapi.yml
  format: yaml
  label: SignWell Bulk Send API
  slug: signwell-bulk-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-bulk-send-api-openapi.yml
- filename: signwell-document-api-openapi.yml
  format: yaml
  label: SignWell Document API
  slug: signwell-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-document-api-openapi.yml
- filename: signwell-me-api-openapi.yml
  format: yaml
  label: SignWell Me API
  slug: signwell-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-me-api-openapi.yml
- filename: signwell-regional-api-openapi.yml
  format: yaml
  label: SignWell Regional API
  slug: signwell-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-regional-api-openapi.yml
- filename: signwell-template-api-openapi.yml
  format: yaml
  label: SignWell Template API
  slug: signwell-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-template-api-openapi.yml
- filename: signwell-webhooks-api-openapi.yml
  format: yaml
  label: SignWell Webhooks API
  slug: signwell-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signwell/openapi/signwell-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signwell.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 14:07:51 2027 GMT
  host: www.signwell.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 16:35:49 2027 GMT
  host: developers.signwell.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SignWell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SignWell, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SignWell
provider_slug: signwell
slug: signwell-domain-security
source_filename: signwell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.signwell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:07:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.signwell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:35:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signwell.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signwell/security/signwell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Documents
- PDF
- Signing
- Templates
- Workflows
- HIPAA
- SOC 2
---
