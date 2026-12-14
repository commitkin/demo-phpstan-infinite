# PHPStan float narrowing and CBOR

[Commitkin](https://www.commitkin.com) runs downstream tests and builds against proposed library changes. This independent historical replay supplies PHPStan to [CBOR's static analysis build](https://github.com/commitkin/demo-cbor-phpstan). Neither project sponsors it.

The two source snapshots are the parent [b7771520](https://github.com/phpstan/phpstan-src/commit/b7771520585415e5f6e1aa2e1419888385439a11) and [eea09a94](https://github.com/phpstan/phpstan-src/commit/eea09a9496b7d04b8e92ea16c6817f1ef04a4733) from [PHPStan #6937](https://github.com/phpstan/phpstan-src/pull/6937). The latter introduces float narrowing for is_infinite(). See [CBOR #197](https://github.com/Spomky-Labs/cbor-php/pull/197) for the downstream fix.

## Source package

Each revision includes the original src, conf, resources, stubs, preload.php and bin/phpstan. Check demo/upstream for its Git SHA and SHA256SUMS for the runtime source and generated metadata. The upstream Composer files are in demo/. The root Composer manifest packages this subset as phpstan/phpstan 2.3.x-dev, with the original source executable instead of a release PHAR. Tests, compiler and optional native Turbo extension are outside the replay.

In the upstream Git checkout at each revision, use Composer 2.11.3 with PHP 8.5.13 and run `composer install --no-dev --no-interaction --prefer-dist`. Both revisions have the same lock. The generated vendor/attributes.php, vendor/turbo-* and vendor/composer/installed.php belong to each snapshot. The rest of vendor/ is frozen once in demo/dependencies.tar.gz, including dependencies and their licenses. The consumer verifies source and dependency hashes, then extracts this shared runtime offline. The build step normalizes file timestamps for repeatable Composer ZIPs. No release version is assigned to the source snapshots.
