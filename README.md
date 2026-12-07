![Laravel Go GDPR Retention](banners/laravel-go-gdpr-retention.png)

# Laravel Go GDPR Retention

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-go-gdpr-retention?style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-gdpr-retention/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-go-gdpr-retention/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-gdpr-retention/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-go-gdpr-retention?style=flat-square)](LICENSE.md)

GDPR retention (Art. 5(1)(e), storage limitation) for [Laravel for Go](https://go.laravel.com): once a column's retention period ends, anonymize it with its own strategy (`Keep` columns are nullified: the legal duty to keep them ended too). Runs daily; tombstones make it idempotent and let `gdpr:retention-reapply` erase data a backup restore brought back. The work is the [laravel-go-privacy](https://github.com/jeffersongoncalves/laravel-go-privacy) engine's, over the retention periods declared with [laravel-go-gdpr](https://github.com/jeffersongoncalves/laravel-go-gdpr).

Go port of [jeffersongoncalves/laravel-gdpr-retention](https://github.com/jeffersongoncalves/laravel-gdpr-retention).

> Laravel for Go is in beta (0.x). This module follows it and may break with it until 1.0.
>
> This module gives you tooling. It does not make you compliant on its own. Retention periods need legal review.

## Installation

```bash
go get github.com/jeffersongoncalves/laravel-go-gdpr-retention
```

```go
import (
	"github.com/jeffersongoncalves/laravel-go-gdpr"
	"github.com/jeffersongoncalves/laravel-go-gdpr-retention"
	"github.com/jeffersongoncalves/laravel-go-privacy"
)

laravel.Options{
	Packages: []laravel.Package{
		gdpr.New(func(cfg *privacy.Config) {
			cfg.Models = []privacy.Model{{Name: "Customer", Table: "customers", Fields: []privacy.Field{
				{Column: "name", Anonymize: privacy.Mask, Retention: privacy.Years(1)},
				{Column: "tax_id", Anonymize: privacy.Keep, Retention: privacy.Years(5)}, // fiscal duty
			}}}
		}),
		gdprretention.New(), // gdpr:retention daily
	},
}
```

Periods count from the model's `RetentionStart` column (`created_at` by default).

## Usage

```bash
your-app gdpr:retention --dry-run   # Customer.name (1y): would anonymize 1
your-app gdpr:retention
your-app gdpr:retention-reapply     # after restoring a backup
```

```go
report, err := gdprretention.Run(ctx, false) // []privacy.RetentionRow{Model, Column, Retention, Records}
n, err := gdprretention.Reapply(ctx)
```

Errors come back as `error` (no hash key, query errors), never a silent zero. Differences from the PHP package: no events or notifications; the engine does the work.

## Testing

```bash
go test ./...
```

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
