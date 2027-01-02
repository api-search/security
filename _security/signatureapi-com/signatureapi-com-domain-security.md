---
api_specs:
- filename: signatureapi-com-deliverables-api-openapi.yml
  format: yaml
  label: signatureapi-com Deliverables API
  slug: signatureapi-com-deliverables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-deliverables-api-openapi.yml
- filename: signatureapi-com-envelopes-api-openapi.yml
  format: yaml
  label: signatureapi-com Envelopes API
  slug: signatureapi-com-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-envelopes-api-openapi.yml
- filename: signatureapi-com-events-api-openapi.yml
  format: yaml
  label: signatureapi-com Events API
  slug: signatureapi-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-events-api-openapi.yml
- filename: signatureapi-com-recipients-api-openapi.yml
  format: yaml
  label: signatureapi-com Recipients API
  slug: signatureapi-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-recipients-api-openapi.yml
- filename: signatureapi-com-senders-api-openapi.yml
  format: yaml
  label: signatureapi-com Senders API
  slug: signatureapi-com-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-senders-api-openapi.yml
- filename: signatureapi-com-uploads-api-openapi.yml
  format: yaml
  label: signatureapi-com Uploads API
  slug: signatureapi-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-uploads-api-openapi.yml
- filename: signatureapi-com-webhooks-api-openapi.yml
  format: yaml
  label: signatureapi-com Webhooks API
  slug: signatureapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signatureapi-com/openapi/signatureapi-com-webhooks-api-openapi.yml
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
  domain: signatureapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 12:32:34 2027 GMT
  host: signatureapi.com
  hsts: false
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
- cert_expires: Jun 18 00:25:46 2027 GMT
  host: api.signatureapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: signatureapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for signatureapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: signatureapi-com
provider_slug: signatureapi-com
slug: signatureapi-com-domain-security
source_filename: signatureapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signatureapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:32:34 2027 GMT\n  hsts: false\n- host: api.signatureapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 00:25:46 2027 GMT\n  hsts: null\ndomains:\n- domain: signatureapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signatureapi-com/security/signatureapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Signature
- Software-as-a-Service
- Compliance
- Automation
---
