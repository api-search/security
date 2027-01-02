---
api_specs:
- filename: comfy-deploy-callbacks-api-openapi.yml
  format: yaml
  label: Comfy Deploy Callbacks API
  slug: comfy-deploy-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comfy-deploy/openapi/comfy-deploy-callbacks-api-openapi.yml
- filename: comfy-deploy-run-api-openapi.yml
  format: yaml
  label: Comfy Deploy Run API
  slug: comfy-deploy-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comfy-deploy/openapi/comfy-deploy-run-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: comfydeploy.com
  spf: true
hosts:
- cert_expires: Jan 31 20:49:47 2027 GMT
  host: comfydeploy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Comfy Deploy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comfy Deploy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Comfy Deploy
provider_slug: comfy-deploy
slug: comfy-deploy-domain-security
source_filename: comfy-deploy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: comfydeploy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:49:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: comfydeploy.com\n  dnssec: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/comfy-deploy/security/comfy-deploy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud GPU
- ComfyUI
- Team Collaboration
- Generative AI
---
