---
api_specs:
- filename: ensighten-authentication-api-openapi.yml
  format: yaml
  label: Ensighten Authentication API
  slug: ensighten-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-authentication-api-openapi.yml
- filename: ensighten-conditions-api-openapi.yml
  format: yaml
  label: Ensighten Conditions API
  slug: ensighten-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-conditions-api-openapi.yml
- filename: ensighten-data-definitions-api-openapi.yml
  format: yaml
  label: Ensighten Data Definitions API
  slug: ensighten-data-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-data-definitions-api-openapi.yml
- filename: ensighten-deployments-api-openapi.yml
  format: yaml
  label: Ensighten Deployments API
  slug: ensighten-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-deployments-api-openapi.yml
- filename: ensighten-event-definitions-api-openapi.yml
  format: yaml
  label: Ensighten Event Definitions API
  slug: ensighten-event-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-event-definitions-api-openapi.yml
- filename: ensighten-git-api-openapi.yml
  format: yaml
  label: Ensighten GIT API
  slug: ensighten-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-git-api-openapi.yml
- filename: ensighten-labels-api-openapi.yml
  format: yaml
  label: Ensighten Labels API
  slug: ensighten-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-labels-api-openapi.yml
- filename: ensighten-publish-paths-api-openapi.yml
  format: yaml
  label: Ensighten Publish Paths API
  slug: ensighten-publish-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-publish-paths-api-openapi.yml
- filename: ensighten-roles-api-openapi.yml
  format: yaml
  label: Ensighten Roles API
  slug: ensighten-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-roles-api-openapi.yml
- filename: ensighten-scim-2-0-api-openapi.yml
  format: yaml
  label: Ensighten SCIM 2.0 API
  slug: ensighten-scim-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-scim-2-0-api-openapi.yml
- filename: ensighten-spaces-api-openapi.yml
  format: yaml
  label: Ensighten Spaces API
  slug: ensighten-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-spaces-api-openapi.yml
- filename: ensighten-tdn-api-openapi.yml
  format: yaml
  label: Ensighten TDN API
  slug: ensighten-tdn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-tdn-api-openapi.yml
- filename: ensighten-users-api-openapi.yml
  format: yaml
  label: Ensighten Users API
  slug: ensighten-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensighten/openapi/ensighten-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cheq.ai
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiary.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 19:27:23 2027 GMT
  host: cheq.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: manageexternalapi.docs.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 14:53:16 2027 GMT
  host: manage-api.ensighten.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ensighten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ensighten, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ensighten
provider_slug: ensighten
slug: ensighten-domain-security
source_filename: ensighten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cheq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:27:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: manageexternalapi.docs.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: manage-api.ensighten.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 14:53:16 2027 GMT\n  hsts: null\ndomains:\n- domain: cheq.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apiary.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ensighten/security/ensighten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Tag Management
- Data Governance
- Client-Side Security
- Consent Management
- Privacy Compliance
- Marketing Technology
---
