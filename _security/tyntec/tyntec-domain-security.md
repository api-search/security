---
api_specs:
- filename: tyntec-number-information-api-openapi.yml
  format: yaml
  label: tyntec Number Information API
  slug: tyntec-number-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tyntec/openapi/tyntec-number-information-api-openapi.yml
- filename: tyntec-number-verification-api-openapi.yml
  format: yaml
  label: tyntec Number Verification API
  slug: tyntec-number-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tyntec/openapi/tyntec-number-verification-api-openapi.yml
- filename: tyntec-service-api-openapi.yml
  format: yaml
  label: tyntec Service API
  slug: tyntec-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tyntec/openapi/tyntec-service-api-openapi.yml
- filename: tyntec-verify-templates-api-openapi.yml
  format: yaml
  label: tyntec Verify Templates API
  slug: tyntec-verify-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tyntec/openapi/tyntec-verify-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:it@tyntec.com"
  - 0 issue "pki.goog"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tyntec.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 08:42:18 2027 GMT
  host: www.tyntec.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.tyntec.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: tyntec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tyntec, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: tyntec
provider_slug: tyntec
slug: tyntec-domain-security
source_filename: tyntec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tyntec.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tyntec.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tyntec.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:it@tyntec.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tyntec/security/tyntec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Number Verification
- CPaaS
- SMS
- WhatsApp
- Phone Number Intelligence
- HLR Lookup
- Two-Factor Authentication
- OTP
- Messaging
- Number Portability
---
