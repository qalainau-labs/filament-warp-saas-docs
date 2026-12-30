# Warp SaaS: test results

Before each release is tagged, the test suite runs on the combinations of PHP, Laravel and database that the changes since the previous release can affect: every combination when database code or `composer.json` changed (except shared code that already passed every combination in another Warp plugin), and fewer otherwise. Each release record lists what ran; a version is released only when everything that ran passed.

| Version | Tested | Combinations |
| --- | --- | --- |
| [0.8.0](0.8.0.md) | 2026-12-26 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.7.0](0.7.0.md) | 2026-12-25 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.6.3](0.6.3.md) | 2026-12-21 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.6.2](0.6.2.md) | 2026-12-13 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.6.1](0.6.1.md) | 2026-12-13 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.6.0](0.6.0.md) | 2026-12-10 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.5.0](0.5.0.md) | 2026-12-07 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [0.4.0](0.4.0.md) | 2026-12-06 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [0.3.0](0.3.0.md) | 2026-12-01 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [0.2.0](0.2.0.md) | 2026-11-25 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [0.1.1](0.1.1.md) | 2026-11-23 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [0.1.0](0.1.0.md) | 2026-11-20 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
