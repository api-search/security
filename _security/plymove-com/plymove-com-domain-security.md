---
api_specs:
- filename: plymove-com-account-api-openapi.yml
  format: yaml
  label: PlyMove Account API
  slug: plymove-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-account-api-openapi.yml
- filename: plymove-com-analyses-api-openapi.yml
  format: yaml
  label: PlyMove Analyses API
  slug: plymove-com-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-analyses-api-openapi.yml
- filename: plymove-com-auth-api-openapi.yml
  format: yaml
  label: PlyMove Auth API
  slug: plymove-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-auth-api-openapi.yml
- filename: plymove-com-billing-api-openapi.yml
  format: yaml
  label: PlyMove Billing API
  slug: plymove-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-billing-api-openapi.yml
- filename: plymove-com-capabilities-api-openapi.yml
  format: yaml
  label: PlyMove Capabilities API
  slug: plymove-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-capabilities-api-openapi.yml
- filename: plymove-com-health-api-openapi.yml
  format: yaml
  label: PlyMove Health API
  slug: plymove-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-health-api-openapi.yml
- filename: plymove-com-internal-api-openapi.yml
  format: yaml
  label: PlyMove Internal API
  slug: plymove-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-internal-api-openapi.yml
- filename: plymove-com-jobs-api-openapi.yml
  format: yaml
  label: PlyMove Jobs API
  slug: plymove-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-jobs-api-openapi.yml
- filename: plymove-com-ready-api-openapi.yml
  format: yaml
  label: PlyMove Ready API
  slug: plymove-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-ready-api-openapi.yml
- filename: plymove-com-storyboard-api-openapi.yml
  format: yaml
  label: PlyMove Storyboard API
  slug: plymove-com-storyboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-storyboard-api-openapi.yml
- filename: plymove-com-webhooks-api-openapi.yml
  format: yaml
  label: PlyMove Webhooks API
  slug: plymove-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plymove-com/openapi/plymove-com-webhooks-api-openapi.yml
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
  dnssec_validated: false
  domain: plymove.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 06:14:09 2027 GMT
  host: plymove.com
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
- cert_expires: Jan 22 02:05:43 2027 GMT
  host: api.plymove.com
  hsts: null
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
name: PlyMove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlyMove, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: PlyMove
provider_slug: plymove-com
slug: plymove-com-domain-security
source_filename: plymove-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plymove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 06:14:09 2027 GMT\n  hsts: false\n- host: api.plymove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 02:05:43 2027 GMT\n  hsts: null\ndomains:\n- domain: plymove.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plymove-com/security/plymove-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Chess
- Education
- Developers
---
