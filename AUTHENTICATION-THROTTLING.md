# Authentication throttling

## Current implementation — 2026-12-04

This document describes the current application branch. Earlier versions of this
file listed configuration and controls that were not wired into that branch.
The source, tests, and deployment configuration must be checked together.

`AuthenticationRequestThrottle` uses atomic PostgreSQL upserts with bounded
hashed slots. Counts commit independently before credential checking/account
creation; failed commands do not erase their attempts. Counts include successful
and failed requests. Fixed windows follow the database clock, so bursts around a
window boundary are possible. Hash-slot collisions conservatively share budgets.

| Environment setting | Default | Meaning |
| --- | ---: | --- |
| `AUTH_WINDOW_SECONDS` | 900 | Shared login, registration, staff-password and checkout-quote window |
| `AUTH_LOGIN_IP_ATTEMPTS` | 20 | Shared customer/staff password requests per address slot |
| `AUTH_LOGIN_ACCOUNT_ATTEMPTS` | 10 | Shared customer/staff requests per normalized email slot |
| `AUTH_LOGIN_GLOBAL_ATTEMPTS` | 500 | Password requests across the application database |
| `AUTH_REGISTRATION_IP_ATTEMPTS` | 10 | Registration requests per address slot |
| `AUTH_REGISTRATION_GLOBAL_ATTEMPTS` | 500 | Registration requests across the application database |

Values must be positive; window maximum is 86,400 seconds and attempt maximum is
1,000,000. Invalid settings fail bean initialization. `AUTH_LOGIN_WINDOW_SECONDS`,
`AUTH_REGISTRATION_WINDOW_SECONDS`, and the other older per-operation settings are
not used by this branch. Existing staff password changes retain 20 address/10
account attempts; checkout quotes retain 30 account/120 address attempts using the
shared window. This task does not add catalog-read, search, cart, contact-form, or
webhook limits and does not claim an order-creation throttle that is not wired here.

Staff password login also retains its independent `AdminLoginThrottle`: 20 address
and 500 global requests per 15 minutes; code sending is capped at three per staff
user per 15 minutes, and verification at 30 per address per 15 minutes. Both shared
and staff-specific budgets apply. Customer/staff logins cannot rotate endpoints
to avoid the shared account budget. There is no permanent account lockout.

Password recovery retains ten request attempts per address per 15 minutes and
three mail opportunities per eligible account per 30 minutes. Reset-token
consumption retains 20 requests per address per 15 minutes. Existing generic
recovery responses and staff-recovery restrictions remain.

Requests over budget return generic HTTP 429 with a conservative full-window
`Retry-After`, which may exceed the actual remaining window. The shared limiter
bounds SQL statements to two seconds and its independent transaction to five;
query failures deny the request with generic 503. Pool acquisition can add latency.
Global/account budgets can temporarily deny legitimate access during deliberate
saturation; tune limits and monitor real traffic before broad rollout.

## Client address and CAPTCHA

Authentication, staff code verification, and password recovery use the explicit
trusted-peer resolver described in [Turnstile integration](TURNSTILE.md). The
resolver ignores spoofed forwarded headers from untrusted peers and requires
`FORWARDED_HEADERS_STRATEGY=NONE`. Only configure verified ingress proxy peers;
restrict alternate origin access and verify real cookie/HTTPS behavior separately.

When enabled, Turnstile adds separate verification budgets before provider calls.
Those budgets do not replace account-aware limits. V75 adds the bounded verification
counter table. No paid limiter service or additional Redis deployment is required.

## Verification scope

Tests use disposable PostgreSQL/Redis services and mocked SDK/provider responses.
Actual production proxy identity, secure session cookies, selected traffic budgets,
Cloudflare hostnames/keys, and origin lockdown require deployment verification.
