Applied CI + code fixes:
- Workspace `Cargo.toml`: set `resolver = "2"`.
- stream-core/adapter.rs: removed unused `StreamExt` import; changed return types to `anyhow::Result<Box<dyn Stream<Item = RawTick> + Send + Unpin>>` and removed `Pin` usages to satisfy trait/Clippy.
- Added robust `.github/workflows/ci.yml`:
  * Uses `${{ github.token }}` for `actions/checkout` and exports `GITHUB_TOKEN`/`GH_TOKEN` to avoid rate limits.
  * Installs `protoc` + Dart `protoc_plugin` and generates `paprika_client/lib/proto/stream.pb.dart` prior to Flutter builds on all platforms.
  * Ensures Flutter platform folders exist; builds Windows/macOS/iOS; on Android, generates a debug keystore and injects `signingConfigs.release` automatically, then builds AAB/APK.
- Ensured `paprika_client/lib/proto/` directory exists in repo.
