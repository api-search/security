---
api_specs:
- filename: wavelengthflow-com-account-api-openapi.yml
  format: yaml
  label: Wavelength Account API
  slug: wavelengthflow-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-account-api-openapi.yml
- filename: wavelengthflow-com-ai-api-openapi.yml
  format: yaml
  label: Wavelength AI API
  slug: wavelengthflow-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-ai-api-openapi.yml
- filename: wavelengthflow-com-flows-api-openapi.yml
  format: yaml
  label: Wavelength Flows API
  slug: wavelengthflow-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-flows-api-openapi.yml
- filename: wavelengthflow-com-mpp-api-openapi.yml
  format: yaml
  label: Wavelength Mpp API
  slug: wavelengthflow-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-mpp-api-openapi.yml
- filename: wavelengthflow-com-organization-api-openapi.yml
  format: yaml
  label: Wavelength Organization API
  slug: wavelengthflow-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-organization-api-openapi.yml
- filename: wavelengthflow-com-sharing-api-openapi.yml
  format: yaml
  label: Wavelength Sharing API
  slug: wavelengthflow-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-sharing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wavelengthflow.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: supabase.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 10:22:47 2027 GMT
  host: wavelengthflow.com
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
- cert_expires: Jan 22 14:22:32 2027 GMT
  host: lnzcwfswvljbijqszxxn.supabase.co
  hsts: null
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
name: Wavelength Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wavelength, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Wavelength
provider_slug: wavelengthflow-com
slug: wavelengthflow-com-domain-security
source_filename: wavelengthflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wavelengthflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:22:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lnzcwfswvljbijqszxxn.supabase.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:22:32 2027 GMT\n  hsts: null\ndomains:\n- domain: wavelengthflow.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: supabase.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wavelengthflow-com/security/wavelengthflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Voice to Diagram
- Process Mapping
- Sales Engineering
- solution architecture
- Integration
- Workflow Automation
---
