# tree-sitter-phpdoc

[![CI](https://github.com/grammar-grove/tree-sitter-phpdoc/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-phpdoc/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for PHPDoc comments, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [claytonrcarter/tree-sitter-phpdoc](https://github.com/claytonrcarter/tree-sitter-phpdoc) and detached from
its fork network; the grammar started as [john-nguyen09/tree-sitter-phpdoc](https://github.com/john-nguyen09/tree-sitter-phpdoc).
Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced
commit. The PHP type rules come from [tree-sitter-php](https://github.com/grammar-grove/tree-sitter-php) and are
vendored under `grammar/` with `grammars:sync`.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- Array return types (`@return int[]`) are only recognized through the Psalm/PHPStan array forms and plain `[]` suffixes.
- The grammar parses PHPDoc blocks, not the PHP code around them; use it injected into PHP comments or on a bare
  `/** ... */` document.
- Unknown tags are read as `tag` nodes without a specialized interpretation.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' and tree-sitter-php contributors' copyright retained.
