---
api_specs:
- filename: eformogi-com-account-api-openapi.yml
  format: yaml
  label: Eformogi Account API
  slug: eformogi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-account-api-openapi.yml
- filename: eformogi-com-admin-api-openapi.yml
  format: yaml
  label: Eformogi Admin API
  slug: eformogi-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-admin-api-openapi.yml
- filename: eformogi-com-agent-protocol-api-openapi.yml
  format: yaml
  label: Eformogi Agent Protocol API
  slug: eformogi-com-agent-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-agent-protocol-api-openapi.yml
- filename: eformogi-com-consent-api-openapi.yml
  format: yaml
  label: Eformogi Consent API
  slug: eformogi-com-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-consent-api-openapi.yml
- filename: eformogi-com-documents-api-openapi.yml
  format: yaml
  label: Eformogi Documents API
  slug: eformogi-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-documents-api-openapi.yml
- filename: eformogi-com-family-api-openapi.yml
  format: yaml
  label: Eformogi Family API
  slug: eformogi-com-family-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-family-api-openapi.yml
- filename: eformogi-com-issuer-api-openapi.yml
  format: yaml
  label: Eformogi Issuer API
  slug: eformogi-com-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-issuer-api-openapi.yml
- filename: eformogi-com-public-api-openapi.yml
  format: yaml
  label: Eformogi Public API
  slug: eformogi-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-public-api-openapi.yml
- filename: eformogi-com-schema-api-openapi.yml
  format: yaml
  label: Eformogi Schema API
  slug: eformogi-com-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-schema-api-openapi.yml
- filename: eformogi-com-sharing-api-openapi.yml
  format: yaml
  label: Eformogi Sharing API
  slug: eformogi-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-sharing-api-openapi.yml
- filename: eformogi-com-system-api-openapi.yml
  format: yaml
  label: Eformogi System API
  slug: eformogi-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-system-api-openapi.yml
- filename: eformogi-com-trust-api-openapi.yml
  format: yaml
  label: Eformogi Trust API
  slug: eformogi-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eformogi-com/openapi/eformogi-com-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eformogi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 22:53:29 2027 GMT
  host: eformogi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eformogi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eformogi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Eformogi
provider_slug: eformogi-com
slug: eformogi-com-domain-security
source_filename: eformogi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eformogi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:53:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eformogi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eformogi-com/security/eformogi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Transcript
- Free
- Privacy
- Open Standard
---
