---
api_specs:
- filename: campfiresms-com-auth-api-openapi.yml
  format: yaml
  label: Campfire SMS Auth API
  slug: campfiresms-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-auth-api-openapi.yml
- filename: campfiresms-com-bridges-api-openapi.yml
  format: yaml
  label: Campfire SMS Bridges API
  slug: campfiresms-com-bridges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-bridges-api-openapi.yml
- filename: campfiresms-com-credential-api-openapi.yml
  format: yaml
  label: Campfire SMS Credential API
  slug: campfiresms-com-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-credential-api-openapi.yml
- filename: campfiresms-com-enrollment-api-openapi.yml
  format: yaml
  label: Campfire SMS Enrollment API
  slug: campfiresms-com-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-enrollment-api-openapi.yml
- filename: campfiresms-com-health-api-openapi.yml
  format: yaml
  label: Campfire SMS Health API
  slug: campfiresms-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-health-api-openapi.yml
- filename: campfiresms-com-installations-api-openapi.yml
  format: yaml
  label: Campfire SMS Installations API
  slug: campfiresms-com-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-installations-api-openapi.yml
- filename: campfiresms-com-join-api-openapi.yml
  format: yaml
  label: Campfire SMS Join API
  slug: campfiresms-com-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-join-api-openapi.yml
- filename: campfiresms-com-login-api-openapi.yml
  format: yaml
  label: Campfire SMS Login API
  slug: campfiresms-com-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-login-api-openapi.yml
- filename: campfiresms-com-public-api-openapi.yml
  format: yaml
  label: Campfire SMS Public API
  slug: campfiresms-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-public-api-openapi.yml
- filename: campfiresms-com-setup-api-openapi.yml
  format: yaml
  label: Campfire SMS Setup API
  slug: campfiresms-com-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-setup-api-openapi.yml
- filename: campfiresms-com-webhooks-api-openapi.yml
  format: yaml
  label: Campfire SMS Webhooks API
  slug: campfiresms-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campfiresms-com/openapi/campfiresms-com-webhooks-api-openapi.yml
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
  domain: campfiresms.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 16:02:50 2027 GMT
  host: campfiresms.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 18:33:28 2027 GMT
  host: api.campfiresms.com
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
name: Campfire SMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Campfire SMS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Campfire SMS
provider_slug: campfiresms-com
slug: campfiresms-com-domain-security
source_filename: campfiresms-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: campfiresms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:02:50 2027 GMT\n  hsts: false\n- host: api.campfiresms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 18:33:28 2027 GMT\n  hsts: null\ndomains:\n- domain: campfiresms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/campfiresms-com/security/campfiresms-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SMS
- Artificial Intelligence
- Automation
- Messaging
- Integration
---
