# Ruby 3.4 Jekyll build recovery — December 11, 2026

Cloudflare's Ruby 3.4.4 builds failed before rendering with Liquid's LoadError: cannot load such file -- bigdecimal. Ruby 3.4 stopped supplying this gem by default. Declare it explicitly in Gemfile. Preserve Jekyll, theme, plugins, output path, content, and deployment settings.

Evidence: MB December 10 deployment 217ecc7f-b416-4bf1-b274-5dc9e4a92683, Analog December 10 70c6c74f-c4fd-44ff-bad5-ad59b6b004cf, Reef December 11 01841638-b52a-4bfe-83a0-6d05efc69371 all failed identically. The other three portfolio repos share the undeclared dependency and receive the same bounded preventive fix.

Validation before push: all 239 production pipeline tests pass; isolated bundle install, explicit bigdecimal/Liquid/Jekyll load, and Jekyll build with the current MB post, minima, feed and sitemap pass on homelab Ruby 3.2.3. Exact Ruby 3.4.4 validation remains the ensuing Cloudflare build and must be verified there. No lockfile was previously present; no runtime state, draft or credential is committed.

Steward evidence and public deployment verification: canonical Blog-Portfolio _docs/STEWARDSHIP_CHECK_20261211.md and private runtime _state/steward/20261211. Existing Cloudflare Git integration remains the deployer. No content or publishing cadence change.
