# Component updater integration

Status: planned; not deployed or connected to North.

## Stage 1: inspect the local browser

Inventory actual component IDs, public key hashes, installer policies, version rules, package types and update URLs in the North source tree. Identify which requests use the Brave updater, which use Chromium/Google services, and which require separate handling. Confirm the exact Omaha request/response version and any CUP or other server authentication requirements before implementing an endpoint.

## Stage 2: local proof of concept

Create one North-owned harmless test component with a dedicated offline signing key. Register the matching public key and ID in North. Build a local test endpoint using the exact protocol expected by the client. Serve versioned signed packages and validate update success, no-update responses, rejected tampered packages, network failures and version rollback protection. Preserve all client security checks.

## Stage 3: hosted distribution

GitHub Releases: versioned public assets. Cloudflare Worker: proposed HTTPS update metadata endpoint. A static manifest can serve as the internal inventory, but is not itself an Omaha response. D1 is optional, not required for the first prototype. Configure the endpoint only after protocol compatibility and required authentication are verified.

## Stage 4: production component migration

Migrate ad-blocking lists, tracking protection and Tor individually, subject to their actual installer requirements, upstream licensing and update mechanisms. Do not proxy arbitrary packages or substitute North signatures for third-party packages without validating the corresponding trust model. Preserve authorized upstream Widevine distribution. Audit remaining Brave network calls.

## Stage 5: browser releases

Implement and test the separate browser installer/update flow, signing, release channels and recovery. No public installer or update endpoint is currently available.
