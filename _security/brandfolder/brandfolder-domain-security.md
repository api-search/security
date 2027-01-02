---
api_specs:
- filename: brandfolder-assets-api-openapi.yml
  format: yaml
  label: Brandfolder Assets API
  slug: brandfolder-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-assets-api-openapi.yml
- filename: brandfolder-attachments-api-openapi.yml
  format: yaml
  label: Brandfolder Attachments API
  slug: brandfolder-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-attachments-api-openapi.yml
- filename: brandfolder-binary-upload-api-openapi.yml
  format: yaml
  label: Brandfolder Binary Upload API
  slug: brandfolder-binary-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-binary-upload-api-openapi.yml
- filename: brandfolder-brandfolders-api-openapi.yml
  format: yaml
  label: Brandfolder Brandfolders API
  slug: brandfolder-brandfolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-brandfolders-api-openapi.yml
- filename: brandfolder-collections-api-openapi.yml
  format: yaml
  label: Brandfolder Collections API
  slug: brandfolder-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-collections-api-openapi.yml
- filename: brandfolder-custom-fields-api-openapi.yml
  format: yaml
  label: Brandfolder Custom Fields API
  slug: brandfolder-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-custom-fields-api-openapi.yml
- filename: brandfolder-invitations-api-openapi.yml
  format: yaml
  label: Brandfolder Invitations API
  slug: brandfolder-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-invitations-api-openapi.yml
- filename: brandfolder-labels-api-openapi.yml
  format: yaml
  label: Brandfolder Labels API
  slug: brandfolder-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-labels-api-openapi.yml
- filename: brandfolder-organizations-api-openapi.yml
  format: yaml
  label: Brandfolder Organizations API
  slug: brandfolder-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-organizations-api-openapi.yml
- filename: brandfolder-sections-api-openapi.yml
  format: yaml
  label: Brandfolder Sections API
  slug: brandfolder-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-sections-api-openapi.yml
- filename: brandfolder-tags-api-openapi.yml
  format: yaml
  label: Brandfolder Tags API
  slug: brandfolder-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-tags-api-openapi.yml
- filename: brandfolder-user-permissions-api-openapi.yml
  format: yaml
  label: Brandfolder User Permissions API
  slug: brandfolder-user-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-user-permissions-api-openapi.yml
- filename: brandfolder-webhooks-api-openapi.yml
  format: yaml
  label: Brandfolder Webhooks API
  slug: brandfolder-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfolder/openapi/brandfolder-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@smartsheet.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brandfolder.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@smartsheet.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartsheet.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  5 23:44:20 2027 GMT
  host: brandfolder.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 21:11:19 2027 GMT
  host: developers.smartsheet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Brandfolder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandfolder, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Brandfolder
provider_slug: brandfolder
slug: brandfolder-domain-security
source_filename: brandfolder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brandfolder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:44:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.smartsheet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:11:19 2027 GMT\n  hsts: false\ndomains:\n- domain: brandfolder.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@smartsheet.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: smartsheet.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@smartsheet.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandfolder/security/brandfolder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Asset Management
- Brand Management
- Assets
- Media
- Collection
- Smartsheet
---
