---
api_specs:
- filename: microsoft-yammer-files-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Files API
  slug: microsoft-yammer-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-files-api-openapi.yml
- filename: microsoft-yammer-groups-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Groups API
  slug: microsoft-yammer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-groups-api-openapi.yml
- filename: microsoft-yammer-messages-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Messages API
  slug: microsoft-yammer-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-messages-api-openapi.yml
- filename: microsoft-yammer-networks-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Networks API
  slug: microsoft-yammer-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-networks-api-openapi.yml
- filename: microsoft-yammer-search-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Search API
  slug: microsoft-yammer-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-search-api-openapi.yml
- filename: microsoft-yammer-subscriptions-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Subscriptions API
  slug: microsoft-yammer-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-subscriptions-api-openapi.yml
- filename: microsoft-yammer-threads-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Threads API
  slug: microsoft-yammer-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-threads-api-openapi.yml
- filename: microsoft-yammer-topics-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Topics API
  slug: microsoft-yammer-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-topics-api-openapi.yml
- filename: microsoft-yammer-users-api-openapi.yml
  format: yaml
  label: Microsoft Yammer Users API
  slug: microsoft-yammer-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-yammer/openapi/microsoft-yammer-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 iodef "mailto:caarecordaware@microsoft.com"
  - 0 issue "microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloud.microsoft
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 09:56:16 2027 GMT
  host: engage.cloud.microsoft
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Yammer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Yammer, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Yammer
provider_slug: microsoft-yammer
slug: microsoft-yammer-domain-security
source_filename: microsoft-yammer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: engage.cloud.microsoft\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:56:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloud.microsoft\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 iodef \"mailto:caarecordaware@microsoft.com\"\n  - 0 issue \"microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-yammer/security/microsoft-yammer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Enterprise Social
- Microsoft
- Social Network
- Viva Engage
- Yammer
---
