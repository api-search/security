---
api_specs:
- filename: sendhub-authentication-api-openapi.yml
  format: yaml
  label: SendHub Authentication API
  slug: sendhub-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhub/openapi/sendhub-authentication-api-openapi.yml
- filename: sendhub-contact-api-openapi.yml
  format: yaml
  label: SendHub Contact API
  slug: sendhub-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhub/openapi/sendhub-contact-api-openapi.yml
- filename: sendhub-group-api-openapi.yml
  format: yaml
  label: SendHub Group API
  slug: sendhub-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhub/openapi/sendhub-group-api-openapi.yml
- filename: sendhub-message-api-openapi.yml
  format: yaml
  label: SendHub Message API
  slug: sendhub-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhub/openapi/sendhub-message-api-openapi.yml
- filename: sendhub-profile-api-openapi.yml
  format: yaml
  label: SendHub Profile API
  slug: sendhub-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhub/openapi/sendhub-profile-api-openapi.yml
- filename: sendhub-thread-api-openapi.yml
  format: yaml
  label: SendHub Thread API
  slug: sendhub-thread-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhub/openapi/sendhub-thread-api-openapi.yml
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
  domain: sendhub.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  1 20:03:01 2027 GMT
  host: sendhub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: api.sendhub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SendHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendHub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SendHub
provider_slug: sendhub
slug: sendhub-domain-security
source_filename: sendhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:03:01 2027 GMT\n  hsts: false\n- host: api.sendhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sendhub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendhub/security/sendhub-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- SMS
- Messaging
- Text Messaging
- Communications
- Marketing
- Webhook
- VoIP
---
