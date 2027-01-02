---
api_specs:
- filename: fortellis-event-relay-data-plane-proxy-asyncapi.yml
  format: yaml
  label: Fortellis Event Relay Data Plane Proxy (AsyncAPI)
  slug: fortellis-event-relay-data-plane
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/cdk-global/asyncapi/fortellis-event-relay-data-plane-proxy-asyncapi.yml
- filename: fortellis-hello-world-asyncapi.yml
  format: yaml
  label: Fortellis AsyncAPI Hello World Reference
  slug: fortellis-async-hello-world
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/cdk-global/asyncapi/fortellis-hello-world-asyncapi.yml
- filename: cdk-global-adopt-api-openapi.yml
  format: yaml
  label: CDK Global Adopt API
  slug: cdk-global-adopt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-adopt-api-openapi.yml
- filename: cdk-global-adopt-delete-api-openapi.yml
  format: yaml
  label: CDK Global adopt delete API
  slug: cdk-global-adopt-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-adopt-delete-api-openapi.yml
- filename: cdk-global-adopt-update-api-openapi.yml
  format: yaml
  label: CDK Global adopt update API
  slug: cdk-global-adopt-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-adopt-update-api-openapi.yml
- filename: cdk-global-cancel-api-openapi.yml
  format: yaml
  label: CDK Global Cancel API
  slug: cdk-global-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-cancel-api-openapi.yml
- filename: cdk-global-create-api-openapi.yml
  format: yaml
  label: CDK Global Create API
  slug: cdk-global-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-create-api-openapi.yml
- filename: cdk-global-events-api-openapi.yml
  format: yaml
  label: CDK Global Events API
  slug: cdk-global-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-events-api-openapi.yml
- filename: cdk-global-manage-api-openapi.yml
  format: yaml
  label: CDK Global Manage API
  slug: cdk-global-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-manage-api-openapi.yml
- filename: cdk-global-query-api-openapi.yml
  format: yaml
  label: CDK Global Query API
  slug: cdk-global-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-query-api-openapi.yml
- filename: cdk-global-service-booking-api-openapi.yml
  format: yaml
  label: CDK Global Service Booking API
  slug: cdk-global-service-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-service-booking-api-openapi.yml
- filename: cdk-global-update-api-openapi.yml
  format: yaml
  label: CDK Global Update API
  slug: cdk-global-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-global/openapi/cdk-global-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "domainadmin@cdk.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cdkglobal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fortellis.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar 14 14:53:27 2027 GMT
  host: www.cdkglobal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 13:02:36 2027 GMT
  host: fortellis.io
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: api.fortellis.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CDK Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CDK Global, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CDK Global
provider_slug: cdk-global
slug: cdk-global-domain-security
source_filename: cdk-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cdkglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 14:53:27 2027 GMT\n  hsts: false\n- host: fortellis.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 13:02:36 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.fortellis.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cdkglobal.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"domainadmin@cdk.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: fortellis.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cdk-global/security/cdk-global-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Dealer Management
- DMS
- Auto Retail
- F&I
- Fixed Operations
- Parts
- CRM
- Digital Retail
- Marketplace
- Developer Platform
- Event
- Webhook
- AsyncAPI
---
