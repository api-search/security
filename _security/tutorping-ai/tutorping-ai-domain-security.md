---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tutorping.ai
  spf: true
hosts:
- cert_expires: Jan 30 12:29:24 2027 GMT
  host: tutorping.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TutorPing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TutorPing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TutorPing
provider_slug: tutorping-ai
slug: tutorping-ai-domain-security
source_filename: tutorping-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tutorping.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:29:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: tutorping.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tutorping-ai/security/tutorping-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Test Prep
- Independent Tutors
---
