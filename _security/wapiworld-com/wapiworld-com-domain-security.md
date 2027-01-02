---
api_specs:
- filename: wapiworld-com-instances-api-openapi.yml
  format: yaml
  label: wapiworld-com Instances API
  slug: wapiworld-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wapiworld-com/openapi/wapiworld-com-instances-api-openapi.yml
- filename: wapiworld-com-messages-api-openapi.yml
  format: yaml
  label: wapiworld-com Messages API
  slug: wapiworld-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wapiworld-com/openapi/wapiworld-com-messages-api-openapi.yml
- filename: wapiworld-com-projects-api-openapi.yml
  format: yaml
  label: wapiworld-com Projects API
  slug: wapiworld-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wapiworld-com/openapi/wapiworld-com-projects-api-openapi.yml
- filename: wapiworld-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: wapiworld-com Webhook subscriptions API
  slug: wapiworld-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wapiworld-com/openapi/wapiworld-com-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wapiworld.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 13 23:04:59 2027 GMT
  host: www.wapiworld.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.wapiworld.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: wapiworld-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wapiworld-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: wapiworld-com
provider_slug: wapiworld-com
slug: wapiworld-com-domain-security
source_filename: wapiworld-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wapiworld.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:04:59 2027 GMT\n  hsts: false\n- host: api.wapiworld.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wapiworld.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wapiworld-com/security/wapiworld-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- WhatsApp
- Developer Platform
- Communications
---
