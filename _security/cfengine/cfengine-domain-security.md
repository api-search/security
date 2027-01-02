---
api_specs:
- filename: cfengine-ai-api-openapi.yml
  format: yaml
  label: Cfengine AI API
  slug: cfengine-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-ai-api-openapi.yml
- filename: cfengine-build-api-openapi.yml
  format: yaml
  label: Cfengine Build API
  slug: cfengine-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-build-api-openapi.yml
- filename: cfengine-cfengine-api-api-openapi.yml
  format: yaml
  label: Cfengine Cfengine API
  slug: cfengine-cfengine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-cfengine-api-api-openapi.yml
- filename: cfengine-cmdb-api-openapi.yml
  format: yaml
  label: Cfengine Cmdb API
  slug: cfengine-cmdb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-cmdb-api-openapi.yml
- filename: cfengine-hosts-api-openapi.yml
  format: yaml
  label: Cfengine Hosts API
  slug: cfengine-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-hosts-api-openapi.yml
- filename: cfengine-inventory-api-openapi.yml
  format: yaml
  label: Cfengine Inventory API
  slug: cfengine-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-inventory-api-openapi.yml
- filename: cfengine-rbac-api-openapi.yml
  format: yaml
  label: Cfengine Rbac API
  slug: cfengine-rbac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-rbac-api-openapi.yml
- filename: cfengine-role-api-openapi.yml
  format: yaml
  label: Cfengine Role API
  slug: cfengine-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-role-api-openapi.yml
- filename: cfengine-user-api-openapi.yml
  format: yaml
  label: Cfengine User API
  slug: cfengine-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfengine/openapi/cfengine-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "pki.goog"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cfengine.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 23:01:43 2027 GMT
  host: cfengine.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 13:16:39 2027 GMT
  host: docs.cfengine.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: hub.cfengine.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cfengine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cfengine, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cfengine
provider_slug: cfengine
slug: cfengine-domain-security
source_filename: cfengine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cfengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:01:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cfengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 28 13:16:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: hub.cfengine.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cfengine.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"pki.goog\"\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cfengine/security/cfengine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Automation
- Infrastructure
- Security
- Compliance
---
