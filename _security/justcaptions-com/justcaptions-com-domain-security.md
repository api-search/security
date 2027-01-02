---
api_specs:
- filename: justcaptions-com-billing-api-openapi.yml
  format: yaml
  label: Just Captions Billing API
  slug: justcaptions-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-billing-api-openapi.yml
- filename: justcaptions-com-correct-api-openapi.yml
  format: yaml
  label: Just Captions Correct API
  slug: justcaptions-com-correct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-correct-api-openapi.yml
- filename: justcaptions-com-emoji-api-openapi.yml
  format: yaml
  label: Just Captions Emoji API
  slug: justcaptions-com-emoji-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-emoji-api-openapi.yml
- filename: justcaptions-com-estimate-api-openapi.yml
  format: yaml
  label: Just Captions Estimate API
  slug: justcaptions-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-estimate-api-openapi.yml
- filename: justcaptions-com-fonts-api-openapi.yml
  format: yaml
  label: Just Captions Fonts API
  slug: justcaptions-com-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-fonts-api-openapi.yml
- filename: justcaptions-com-health-api-openapi.yml
  format: yaml
  label: Just Captions Health API
  slug: justcaptions-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-health-api-openapi.yml
- filename: justcaptions-com-keys-api-openapi.yml
  format: yaml
  label: Just Captions Keys API
  slug: justcaptions-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-keys-api-openapi.yml
- filename: justcaptions-com-limits-api-openapi.yml
  format: yaml
  label: Just Captions Limits API
  slug: justcaptions-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-limits-api-openapi.yml
- filename: justcaptions-com-pricing-api-openapi.yml
  format: yaml
  label: Just Captions Pricing API
  slug: justcaptions-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-pricing-api-openapi.yml
- filename: justcaptions-com-signup-api-openapi.yml
  format: yaml
  label: Just Captions Signup API
  slug: justcaptions-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-signup-api-openapi.yml
- filename: justcaptions-com-styles-api-openapi.yml
  format: yaml
  label: Just Captions Styles API
  slug: justcaptions-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-styles-api-openapi.yml
- filename: justcaptions-com-transcribe-api-openapi.yml
  format: yaml
  label: Just Captions Transcribe API
  slug: justcaptions-com-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-transcribe-api-openapi.yml
- filename: justcaptions-com-translate-api-openapi.yml
  format: yaml
  label: Just Captions Translate API
  slug: justcaptions-com-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-translate-api-openapi.yml
- filename: justcaptions-com-usage-api-openapi.yml
  format: yaml
  label: Just Captions Usage API
  slug: justcaptions-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: justcaptions.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 16:51:54 2027 GMT
  host: justcaptions.com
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
- cert_expires: Feb 28 17:37:06 2027 GMT
  host: api.justcaptions.com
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
name: Just Captions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Just Captions, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Just Captions
provider_slug: justcaptions-com
slug: justcaptions-com-domain-security
source_filename: justcaptions-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: justcaptions.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:51:54 2027 GMT\n  hsts: false\n- host: api.justcaptions.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:37:06 2027 GMT\n  hsts: null\ndomains:\n- domain: justcaptions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justcaptions-com/security/justcaptions-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Video
- Artificial Intelligence
- Captioning
- Productivity
- Software-as-a-Service
- Company
---
