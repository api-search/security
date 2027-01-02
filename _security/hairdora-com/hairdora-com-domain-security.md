---
api_specs:
- filename: hairdora-com-appointments-api-openapi.yml
  format: yaml
  label: HairDora Appointments API
  slug: hairdora-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-appointments-api-openapi.yml
- filename: hairdora-com-clients-api-openapi.yml
  format: yaml
  label: HairDora Clients API
  slug: hairdora-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-clients-api-openapi.yml
- filename: hairdora-com-keys-api-openapi.yml
  format: yaml
  label: HairDora Keys API
  slug: hairdora-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-keys-api-openapi.yml
- filename: hairdora-com-salons-api-openapi.yml
  format: yaml
  label: HairDora Salons API
  slug: hairdora-com-salons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-salons-api-openapi.yml
- filename: hairdora-com-services-api-openapi.yml
  format: yaml
  label: HairDora Services API
  slug: hairdora-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-services-api-openapi.yml
- filename: hairdora-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: HairDora Webhook subscriptions API
  slug: hairdora-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-webhook-subscriptions-api-openapi.yml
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
  domain: hairdora.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 13 16:44:10 2027 GMT
  host: www.hairdora.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 16:44:10 2027 GMT
  host: api.hairdora.com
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
name: HairDora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HairDora, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HairDora
provider_slug: hairdora-com
slug: hairdora-com-domain-security
source_filename: hairdora-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hairdora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 16:44:10 2027 GMT\n  hsts: false\n- host: api.hairdora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 16:44:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hairdora.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hairdora-com/security/hairdora-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Salon
- Software
- Management
- Booking
- Hair
---
