---
api_specs:
- filename: jamframe-com-ai-api-openapi.yml
  format: yaml
  label: JamFrame AI API
  slug: jamframe-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-ai-api-openapi.yml
- filename: jamframe-com-auth-api-openapi.yml
  format: yaml
  label: JamFrame Auth API
  slug: jamframe-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-auth-api-openapi.yml
- filename: jamframe-com-designs-api-openapi.yml
  format: yaml
  label: JamFrame Designs API
  slug: jamframe-com-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-designs-api-openapi.yml
- filename: jamframe-com-figma-import-api-openapi.yml
  format: yaml
  label: JamFrame Figma import API
  slug: jamframe-com-figma-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-figma-import-api-openapi.yml
- filename: jamframe-com-public-forms-api-openapi.yml
  format: yaml
  label: JamFrame Public forms API
  slug: jamframe-com-public-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-public-forms-api-openapi.yml
- filename: jamframe-com-public-urls-api-openapi.yml
  format: yaml
  label: JamFrame Public URLs API
  slug: jamframe-com-public-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-public-urls-api-openapi.yml
- filename: jamframe-com-render-api-openapi.yml
  format: yaml
  label: JamFrame Render API
  slug: jamframe-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-render-api-openapi.yml
- filename: jamframe-com-signed-urls-api-openapi.yml
  format: yaml
  label: JamFrame Signed URLs API
  slug: jamframe-com-signed-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-signed-urls-api-openapi.yml
- filename: jamframe-com-social-api-openapi.yml
  format: yaml
  label: JamFrame Social API
  slug: jamframe-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-social-api-openapi.yml
- filename: jamframe-com-webhooks-api-openapi.yml
  format: yaml
  label: JamFrame Webhooks API
  slug: jamframe-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-webhooks-api-openapi.yml
- filename: jamframe-com-workflows-api-openapi.yml
  format: yaml
  label: JamFrame Workflows API
  slug: jamframe-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jamframe-com/openapi/jamframe-com-workflows-api-openapi.yml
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
  domain: jamframe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 11 07:11:23 2027 GMT
  host: jamframe.com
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
- cert_expires: May 30 06:46:42 2027 GMT
  host: app.jamframe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 30 06:46:42 2027 GMT
  host: api.jamframe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JamFrame Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JamFrame, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JamFrame
provider_slug: jamframe-com
slug: jamframe-com-domain-security
source_filename: jamframe-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jamframe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:11:23 2027 GMT\n  hsts: false\n- host: app.jamframe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 06:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.jamframe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 06:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jamframe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n \
  \ txt_verifications:\n  - ahrefs\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jamframe-com/security/jamframe-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Design
- Social Media
---
