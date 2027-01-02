---
api_specs:
- filename: vagrant-boxes-api-openapi.yml
  format: yaml
  label: Vagrant Boxes API
  slug: vagrant-boxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagrant/openapi/vagrant-boxes-api-openapi.yml
- filename: vagrant-providers-api-openapi.yml
  format: yaml
  label: Vagrant Providers API
  slug: vagrant-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagrant/openapi/vagrant-providers-api-openapi.yml
- filename: vagrant-registries-api-openapi.yml
  format: yaml
  label: Vagrant Registries API
  slug: vagrant-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagrant/openapi/vagrant-registries-api-openapi.yml
- filename: vagrant-search-api-openapi.yml
  format: yaml
  label: Vagrant Search API
  slug: vagrant-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagrant/openapi/vagrant-search-api-openapi.yml
- filename: vagrant-versions-api-openapi.yml
  format: yaml
  label: Vagrant Versions API
  slug: vagrant-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vagrant/openapi/vagrant-versions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hashicorp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vagrantup.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 09:36:01 2027 GMT
  host: developer.hashicorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 13:53:54 2027 GMT
  host: www.vagrantup.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 07:08:12 2027 GMT
  host: app.vagrantup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vagrant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vagrant, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vagrant
provider_slug: vagrant
slug: vagrant-domain-security
source_filename: vagrant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.vagrantup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:53:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.vagrantup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 29 07:08:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hashicorp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vagrantup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vagrant/security/vagrant-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DevOps
- Virtualization
- Developer Environments
- Box
- Cloud
- HashiCorp
- Infrastructure
---
