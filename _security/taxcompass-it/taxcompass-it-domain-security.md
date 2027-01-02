---
api_specs:
- filename: taxcompass-it-account-api-openapi.yml
  format: yaml
  label: TaxCompass Account API
  slug: taxcompass-it-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-account-api-openapi.yml
- filename: taxcompass-it-autopilot-api-openapi.yml
  format: yaml
  label: TaxCompass Autopilot API
  slug: taxcompass-it-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-autopilot-api-openapi.yml
- filename: taxcompass-it-calculate-api-openapi.yml
  format: yaml
  label: TaxCompass Calculate API
  slug: taxcompass-it-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-calculate-api-openapi.yml
- filename: taxcompass-it-chat-api-openapi.yml
  format: yaml
  label: TaxCompass Chat API
  slug: taxcompass-it-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-chat-api-openapi.yml
- filename: taxcompass-it-conversations-api-openapi.yml
  format: yaml
  label: TaxCompass Conversations API
  slug: taxcompass-it-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-conversations-api-openapi.yml
- filename: taxcompass-it-directory-api-openapi.yml
  format: yaml
  label: TaxCompass Directory API
  slug: taxcompass-it-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-directory-api-openapi.yml
- filename: taxcompass-it-meta-api-openapi.yml
  format: yaml
  label: TaxCompass Meta API
  slug: taxcompass-it-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-meta-api-openapi.yml
- filename: taxcompass-it-plan-api-openapi.yml
  format: yaml
  label: TaxCompass Plan API
  slug: taxcompass-it-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-plan-api-openapi.yml
- filename: taxcompass-it-posthog-proxy-api-openapi.yml
  format: yaml
  label: TaxCompass Posthog Proxy API
  slug: taxcompass-it-posthog-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-posthog-proxy-api-openapi.yml
- filename: taxcompass-it-setup-with-us-api-openapi.yml
  format: yaml
  label: TaxCompass Setup With Us API
  slug: taxcompass-it-setup-with-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-setup-with-us-api-openapi.yml
- filename: taxcompass-it-source-api-openapi.yml
  format: yaml
  label: TaxCompass Source API
  slug: taxcompass-it-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-source-api-openapi.yml
- filename: taxcompass-it-sources-api-openapi.yml
  format: yaml
  label: TaxCompass Sources API
  slug: taxcompass-it-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-sources-api-openapi.yml
- filename: taxcompass-it-waitlist-api-openapi.yml
  format: yaml
  label: TaxCompass Waitlist API
  slug: taxcompass-it-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxcompass-it/openapi/taxcompass-it-waitlist-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "microsoft.com"
  - 0 iodef "mailto:operations@taxcompass.it"
  - 0 issue "digicert.com"
  - 0 issue "geotrust.com"
  - 0 issue "digitalcertvalidation.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taxcompass.it
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: taxcompass.it
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.taxcompass.it
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TaxCompass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaxCompass, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TaxCompass
provider_slug: taxcompass-it
slug: taxcompass-it-domain-security
source_filename: taxcompass-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taxcompass.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.taxcompass.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: taxcompass.it\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"microsoft.com\"\n  - 0 iodef \"mailto:operations@taxcompass.it\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"digitalcertvalidation.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/taxcompass-it/security/taxcompass-it-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tax
- Italy
- Artificial Intelligence
- Business
- Entrepreneurship
---
