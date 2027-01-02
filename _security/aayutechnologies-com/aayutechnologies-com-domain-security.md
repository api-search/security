---
api_specs:
- filename: aayutechnologies-com-as2-gateway-postman-collection.json
  format: json
  label: AS2 Gateway REST API
  slug: as2-gateway-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/aayutechnologies-com/postman/aayutechnologies-com-as2-gateway-postman-collection.json
- filename: aayutechnologies-com-edi-generator-postman-collection.json
  format: json
  label: EDI Generator REST API
  slug: edi-generator-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/aayutechnologies-com/postman/aayutechnologies-com-edi-generator-postman-collection.json
- filename: aayutechnologies-com-authorization-api-openapi.yml
  format: yaml
  label: Aayu Technologies Authorization API
  slug: aayutechnologies-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-authorization-api-openapi.yml
- filename: aayutechnologies-com-certificate-api-openapi.yml
  format: yaml
  label: Aayu Technologies Certificate API
  slug: aayutechnologies-com-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-certificate-api-openapi.yml
- filename: aayutechnologies-com-inbox-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Inbox Messages API
  slug: aayutechnologies-com-inbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-inbox-messages-api-openapi.yml
- filename: aayutechnologies-com-outbox-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Outbox Messages API
  slug: aayutechnologies-com-outbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-outbox-messages-api-openapi.yml
- filename: aayutechnologies-com-partner-api-openapi.yml
  format: yaml
  label: Aayu Technologies Partner API
  slug: aayutechnologies-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-partner-api-openapi.yml
- filename: aayutechnologies-com-sending-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Sending Messages API
  slug: aayutechnologies-com-sending-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-sending-messages-api-openapi.yml
- filename: aayutechnologies-com-station-api-openapi.yml
  format: yaml
  label: Aayu Technologies Station API
  slug: aayutechnologies-com-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-station-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aayutechnologies.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - microsoft
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: aayutechnologies.com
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
name: Aayu Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aayu Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aayu Technologies
provider_slug: aayutechnologies-com
slug: aayutechnologies-com-domain-security
source_filename: aayutechnologies-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aayutechnologies.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aayutechnologies.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - atlassian\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aayutechnologies-com/security/aayutechnologies-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AS2
- EDI
- Managed File Transfer
- SFTP
- B2B Integration
- File Transfer
- Webhooks
---
