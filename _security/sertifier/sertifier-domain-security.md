---
api_specs:
- filename: sertifier-attributes-api-openapi.yml
  format: yaml
  label: Sertifier Attributes API
  slug: sertifier-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-attributes-api-openapi.yml
- filename: sertifier-authentication-api-openapi.yml
  format: yaml
  label: Sertifier Authentication API
  slug: sertifier-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-authentication-api-openapi.yml
- filename: sertifier-campaigns-api-openapi.yml
  format: yaml
  label: Sertifier Campaigns API
  slug: sertifier-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-campaigns-api-openapi.yml
- filename: sertifier-credentials-api-openapi.yml
  format: yaml
  label: Sertifier Credentials API
  slug: sertifier-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-credentials-api-openapi.yml
- filename: sertifier-designs-api-openapi.yml
  format: yaml
  label: Sertifier Designs API
  slug: sertifier-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-designs-api-openapi.yml
- filename: sertifier-details-api-openapi.yml
  format: yaml
  label: Sertifier Details API
  slug: sertifier-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-details-api-openapi.yml
- filename: sertifier-email-templates-api-openapi.yml
  format: yaml
  label: Sertifier Email Templates API
  slug: sertifier-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-email-templates-api-openapi.yml
- filename: sertifier-recipients-api-openapi.yml
  format: yaml
  label: Sertifier Recipients API
  slug: sertifier-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-recipients-api-openapi.yml
- filename: sertifier-webhooks-api-openapi.yml
  format: yaml
  label: Sertifier Webhooks API
  slug: sertifier-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sertifier/openapi/sertifier-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sertifier.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiary.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 10 13:14:57 2027 GMT
  host: sertifier.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: sertifier.docs.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 13:14:57 2027 GMT
  host: b2b.sertifier.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sertifier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sertifier, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sertifier
provider_slug: sertifier
slug: sertifier-domain-security
source_filename: sertifier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sertifier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 13:14:57 2027 GMT\n  hsts: false\n- host: sertifier.docs.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: b2b.sertifier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 13:14:57 2027 GMT\n  hsts: false\ndomains:\n- domain: sertifier.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apiary.io\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sertifier/security/sertifier-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Digital Credentials
- Certificates
- Badges
- Open Badges
- Verifiable Credentials
- Credentialing
- EdTech
---
