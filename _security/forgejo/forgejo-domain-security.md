---
api_specs:
- filename: forgejo-activitypub-api-openapi.yml
  format: yaml
  label: Forgejo Activitypub API
  slug: forgejo-activitypub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-activitypub-api-openapi.yml
- filename: forgejo-admin-api-openapi.yml
  format: yaml
  label: Forgejo Admin API
  slug: forgejo-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-admin-api-openapi.yml
- filename: forgejo-issue-api-openapi.yml
  format: yaml
  label: Forgejo Issue API
  slug: forgejo-issue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-issue-api-openapi.yml
- filename: forgejo-miscellaneous-api-openapi.yml
  format: yaml
  label: Forgejo Miscellaneous API
  slug: forgejo-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-miscellaneous-api-openapi.yml
- filename: forgejo-notification-api-openapi.yml
  format: yaml
  label: Forgejo Notification API
  slug: forgejo-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-notification-api-openapi.yml
- filename: forgejo-organization-api-openapi.yml
  format: yaml
  label: Forgejo Organization API
  slug: forgejo-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-organization-api-openapi.yml
- filename: forgejo-package-api-openapi.yml
  format: yaml
  label: Forgejo Package API
  slug: forgejo-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-package-api-openapi.yml
- filename: forgejo-repository-api-openapi.yml
  format: yaml
  label: Forgejo Repository API
  slug: forgejo-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-repository-api-openapi.yml
- filename: forgejo-settings-api-openapi.yml
  format: yaml
  label: Forgejo Settings API
  slug: forgejo-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-settings-api-openapi.yml
- filename: forgejo-user-api-openapi.yml
  format: yaml
  label: Forgejo User API
  slug: forgejo-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgejo/openapi/forgejo-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: forgejo.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 05:16:29 2027 GMT
  host: forgejo.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 02:53:41 2027 GMT
  host: code.forgejo.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Forgejo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forgejo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Forgejo
provider_slug: forgejo
slug: forgejo-domain-security
source_filename: forgejo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgejo.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:16:29 2027 GMT\n  hsts: false\n- host: code.forgejo.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:53:41 2027 GMT\n  hsts: false\ndomains:\n- domain: forgejo.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forgejo/security/forgejo-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Version Control
- Self-Hosted
- DevOps
- CI/CD
- Open Source
- Forge
- Repositories
- Issues
- Pull Requests
---
