---
api_specs:
- filename: smsvertpro-com-authentification-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Authentification API
  slug: smsvertpro-com-authentification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-authentification-api-openapi.yml
- filename: smsvertpro-com-compte-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Compte API
  slug: smsvertpro-com-compte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-compte-api-openapi.yml
- filename: smsvertpro-com-contacts-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Contacts API
  slug: smsvertpro-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-contacts-api-openapi.yml
- filename: smsvertpro-com-envoi-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Envoi API
  slug: smsvertpro-com-envoi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-envoi-api-openapi.yml
- filename: smsvertpro-com-liste-noire-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Liste noire API
  slug: smsvertpro-com-liste-noire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-liste-noire-api-openapi.yml
- filename: smsvertpro-com-otp-api-openapi.yml
  format: yaml
  label: SMS Vert Pro OTP API
  slug: smsvertpro-com-otp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-otp-api-openapi.yml
- filename: smsvertpro-com-rapports-et-reponses-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Rapports et réponses API
  slug: smsvertpro-com-rapports-et-reponses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-rapports-et-reponses-api-openapi.yml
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
  domain: smsvertpro.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 01:06:18 2027 GMT
  host: www.smsvertpro.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SMS Vert Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMS Vert Pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SMS Vert Pro
provider_slug: smsvertpro-com
slug: smsvertpro-com-domain-security
source_filename: smsvertpro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smsvertpro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 01:06:18 2027 GMT\n  hsts: false\ndomains:\n- domain: smsvertpro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smsvertpro-com/security/smsvertpro-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SMS
- Marketing
- Messaging
- France
- MCP
- OTP
- RCS
- Transactional Messaging
---
