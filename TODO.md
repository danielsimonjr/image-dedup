# TODO

- [x] ~~2026-10-01 10:27 Rust CLI (package `imgdedup`): a pure-Rust library plus binary with MD5 fast
      path, pHash, dHash, 256x256 SSIM, confidence rule, 50-megapixel decode guard, Union-Find,
      keeper = highest pixel count then larger file. Dry run by default with a TSV report;
      `--apply` sends DELETE copies to the Recycle Bin; low-confidence matches are REVIEW and are
      never deleted without `--include-low-confidence`. Test-first, clippy clean, end-to-end on a
      copy of `test_images/`.
      Done: 58 tests pass, clippy `-D warnings` clean, end-to-end recycled 8 of 14 copies of
      `test_images/` into 4 keepers. The Recycle Bin call vetoes any item Windows would delete
      permanently (a network path is refused and left in place).~~ (done, dab625f, 25cb077, 9aea33c)
- [ ] Keeper rule: a group of same-size images keeps the LARGER file, so `city_backup.jpg`
      (157 KB JPEG) wins over `city_photo.png` (14 KB PNG) and the lossless copy is deleted. Decide
      whether a lossless format should win a pixel-count tie.
- [x] ~~2026-12-10 22:59 Port `src/recycle_bin.rs` to `windows` and `windows-core` 0.101 (Dependabot
      PR 13): keep the same `IFileOperation` call sequence and flags, so the Recycle Bin call still
      cannot delete permanently.
      Done: sink state is `Arc<Seen>` (atomic and mutex); same call sequence and flags; 61 tests pass.~~ (done, PR #13 / 7a8cccb)
