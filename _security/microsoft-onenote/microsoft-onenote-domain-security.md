---
api_specs:
- filename: microsoft-onenote-groups-site-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Groups.site API
  slug: microsoft-onenote-groups-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-groups-site-api-openapi.yml
- filename: microsoft-onenote-me-onenote-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Me.onenote API
  slug: microsoft-onenote-me-onenote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-me-onenote-api-openapi.yml
- filename: microsoft-onenote-notebooks-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Notebooks API
  slug: microsoft-onenote-notebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-notebooks-api-openapi.yml
- filename: microsoft-onenote-pages-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Pages API
  slug: microsoft-onenote-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-pages-api-openapi.yml
- filename: microsoft-onenote-sectiongroups-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Section Groups API
  slug: microsoft-onenote-sectiongroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-sectiongroups-api-openapi.yml
- filename: microsoft-onenote-sections-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Sections API
  slug: microsoft-onenote-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-sections-api-openapi.yml
- filename: microsoft-onenote-groups-onenote-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Groups.onenote API
  slug: microsoft-onenote-groups-onenote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-groups-onenote-api-openapi.yml
- filename: microsoft-onenote-sites-onenote-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Sites.onenote API
  slug: microsoft-onenote-sites-onenote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-sites-onenote-api-openapi.yml
- filename: microsoft-onenote-users-onenote-api-openapi.yml
  format: yaml
  label: Microsoft OneNote Users.onenote API
  slug: microsoft-onenote-users-onenote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onenote/openapi/microsoft-onenote-users-onenote-api-openapi.yml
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
  domain: azure.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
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
hosts:
- cert_expires: Mar  8 17:01:23 2027 GMT
  host: portal.azure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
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
name: Microsoft OneNote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft OneNote, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft OneNote
provider_slug: microsoft-onenote
slug: microsoft-onenote-domain-security
source_filename: microsoft-onenote-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.azure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:01:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: azure.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-onenote/security/microsoft-onenote-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Microsoft
- Microsoft 365
- Notebooks
- Notes
- Productivity
---
