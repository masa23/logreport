# Changelog

## [v0.1.7](https://github.com/masa23/logreport/compare/v0.1.6...v0.1.7) - 2026-12-25

- Bump google.golang.org/grpc from 1.79.3 to 1.83.2 by @dependabot[bot] in https://github.com/masa23/logreport/pull/30
- GitHub ActionsをコミットSHAに固定 by @masa23 in https://github.com/masa23/logreport/pull/32
- Bump github.com/grpc-ecosystem/grpc-gateway/v2 from 2.25.1 to 2.29.0 by @dependabot[bot] in https://github.com/masa23/logreport/pull/33

## [v0.1.6](https://github.com/masa23/logreport/compare/v0.1.5...v0.1.6) - 2026-05-01
- Bump google.golang.org/grpc from 1.70.0 to 1.79.3 by @dependabot[bot] in https://github.com/masa23/logreport/pull/27
- Bump go.opentelemetry.io/otel/sdk from 1.40.0 to 1.43.0 by @dependabot[bot] in https://github.com/masa23/logreport/pull/29

## [v0.1.5](https://github.com/masa23/logreport/compare/v0.1.4...v0.1.5) - 2026-03-17
- 最後のメトリクスを取得するAPIを実装する by @ophum in https://github.com/masa23/logreport/pull/24
- Bump go.opentelemetry.io/otel/sdk from 1.34.0 to 1.40.0 by @dependabot[bot] in https://github.com/masa23/logreport/pull/26

## [v0.1.4](https://github.com/masa23/logreport/compare/v0.1.3...v0.1.4) - 2026-01-09
- ItemCountのメトリックのキーの扱いをexporterに委ねる by @ophum in https://github.com/masa23/logreport/pull/22

## [v0.1.3](https://github.com/masa23/logreport/compare/v0.1.2...v0.1.3) - 2025-10-30
- epochが失われていた by @masa23 in https://github.com/masa23/logreport/pull/20

## [v0.1.2](https://github.com/masa23/logreport/compare/v0.1.1...v0.1.2) - 2025-09-30
- Add tagpr by @masa23 in https://github.com/masa23/logreport/pull/18

## [v0.1.1](https://github.com/masa23/logreport/compare/v0.1.0...v0.1.1) - 2025-08-31
- Bump golang.org/x/net from 0.34.0 to 0.38.0 by @dependabot[bot] in https://github.com/masa23/logreport/pull/15
- Retry周りを設定ファイルで変更できるよう実装 by @masa23 in https://github.com/masa23/logreport/pull/16
- README update by @masa23 in https://github.com/masa23/logreport/pull/17

## [v0.1.0](https://github.com/masa23/logreport/compare/v0.0.9...v0.1.0) - 2025-03-25
- graphiteの実装をexporterというレイヤーで抽象化する by @ophum in https://github.com/masa23/logreport/pull/12
- otlpgrpcでメトリックを送信できるようにする by @ophum in https://github.com/masa23/logreport/pull/13

## [v0.0.9](https://github.com/masa23/logreport/compare/v0.0.8...v0.0.9) - 2025-01-27
- SIGHUPで新しく接続したGraphiteを利用するように修正。また古い接続を切るようにする。 by @ophum in https://github.com/masa23/logreport/pull/10

## [v0.0.8](https://github.com/masa23/logreport/compare/v0.0.7...v0.0.8) - 2024-08-18
- ci:github actionsに対応 by @masa23 in https://github.com/masa23/logreport/pull/9

## [v0.0.7](https://github.com/masa23/logreport/compare/v0.0.6...v0.0.7) - 2023-05-26
- Float値が正しく扱えていない不具合を修正 by @masa23 in https://github.com/masa23/logreport/pull/8

## [v0.0.6](https://github.com/masa23/logreport/compare/v0.0.5...v0.0.6) - 2023-05-17
- 一部コードをリファクタリング by @masa23 in https://github.com/masa23/logreport/pull/7

## [v0.0.5](https://github.com/masa23/logreport/compare/v0.0.4...v0.0.5) - 2023-05-17
- Filterのチェックする値を複数指定できるように変更 by @masa23 in https://github.com/masa23/logreport/pull/6

## [v0.0.4](https://github.com/masa23/logreport/compare/v0.0.3...v0.0.4) - 2023-03-31
- gotailのBufferSizeを変更できるよう修正 by @masa23 in https://github.com/masa23/logreport/pull/5

## [v0.0.3](https://github.com/masa23/logreport/compare/v0.0.2...v0.0.3) - 2023-02-14

## [v0.0.2](https://github.com/masa23/logreport/compare/v0.0.1...v0.0.2) - 2021-05-17
- ltsvlog v3 対応、errstack対応 by @nozomi1773 in https://github.com/masa23/logreport/pull/2
- json対応、goreleaser対応 by @masa23 in https://github.com/masa23/logreport/pull/3
- jsonログの修正 by @masa23 in https://github.com/masa23/logreport/pull/4

## [v0.0.1](https://github.com/masa23/logreport/commits/v0.0.1) - 2021-05-11
