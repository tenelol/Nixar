# nixar

Go標準の `net/http` に、ルーティング・ミドルウェア・レスポンス用のヘルパーを少しだけ足した小さなWebフレームワークと、それをビルド・配布するための Nix flake（パッケージ、テンプレート、NixOS モジュール）のセットです。

> [!NOTE]
> **このリポジトリの状態（2026年12月時点）**
> Goを書く経験を積むことと、Webフレームワークが内部で何をしているかを理解することを目的に作った個人プロジェクトです。開発は2025年12月で止まっていて、今後更新する予定はありません。
> 本番環境での利用は想定していません。下の「既知の制限」のとおり、実用のフレームワークと比べて足りない機能が多くあります。

## このリポジトリについて

### 目的
- Goで実際に動くものを書いてみること
- ルーティングやミドルウェアなど、Webフレームワークが `net/http` の上で何をしているのかを、小さく作って理解すること

### どうやって作ったか
- 2025年11月、題材として自分のポートフォリオサイトを配信するところから作り始めました（最初の名前は `mywebfw`）。
- コードの大部分は、ChatGPTと壁打ちしながら出てきたものをコピー＆ペーストして組み立てたものです。一行ずつ自分で設計・実装したものではありません。
- 2025年12月に、フレームワーク部分をポートフォリオから切り分けて `nixar` と名付け、`nix flake init` 用のテンプレートと NixOS モジュールを付けました。
- 2025年12月22日に、ポートフォリオのコードを取り除いてサンプルアプリに置き換え、テストとREADMEを追加しました。これが最後のコード変更です。

### 規模
- フレームワーク本体（`framework/`、テストを除く）は約280行で、Go標準ライブラリ以外の依存はありません。
- テストは3件です（パスパラメータとワイルドカードのルーティング、静的ファイルのキャッシュ無効ヘッダ）。

### 動作確認（2026年12月9日、x86_64-linux）
- `go vet ./...` と `go test ./...` が通る
- `nix build` と `nix flake check`（テストの実行を含む）が通る
- サンプルサーバを起動すると、`/`、`/about`、`/api/hello`、`/health`、`/static/style.css` が 200 を返す
- `nix flake init -t` で展開したテンプレートが `nix build` できる（nixpkgs は本体の `flake.lock` と同じリビジョンに固定して確認）
- NixOS モジュールは設定の評価までを確認しました。実機やVMでサービスが起動するかは確認していません

## 仕組み
`App` は `http.Handler` を実装しているので、`http.ListenAndServe` にそのまま渡せます。1つのリクエストは次の順に処理されます。

1. `App.ServeHTTP` が、`Use` で登録されたミドルウェアをルーターの外側に巻き付けて、ハンドラの連鎖を作ります。先に登録したミドルウェアほど外側になります。この連鎖はリクエストのたびに組み直しています。
2. レスポンスライター、リクエスト、パスパラメータをまとめた `Context` を作り、連鎖の先頭から呼び出します。
3. 連鎖の一番内側でルーターが、登録された順にルートを調べ、HTTPメソッドとパスの両方が一致した最初のルートのハンドラを呼びます。どれにも一致しなければ 404 を返します。
4. パスは `/` で区切ったセグメント単位で比べます。`:name` は1つのセグメントに、`*name` はそれ以降のすべてに一致し、一致した値は `ctx.Param("name")` で取り出せます。
5. 既存の `http.Handler` は `WrapHTTPHandler` で包むと nixar のハンドラとして登録できます。静的ファイルの配信は、これを使って標準の `http.FileServer` を呼んでいるだけです。

Nix 側の構成は次のとおりです。

- `packages.default`: `buildGoModule` でサンプルサーバをビルドし、HTMLと静的ファイルを `share/nixar/` に同梱します。
- `templates.default`: `nix flake init -t github:tenelol/nixar` で、nixar を Go モジュールとして読み込む最小アプリの雛形を展開します。
- `nixosModules.nixar`: サンプルサーバを systemd サービスとして動かします。

## 使い方

> [!IMPORTANT]
> flake は `x86_64-linux` 専用です。macOS などでは `nix run` / `nix build` は使えません（Goモジュールとしては使えます）。

### テンプレートから始める（Nix）
```bash
mkdir myapp
cd myapp
nix flake init -t github:tenelol/nixar
nix run
```

### Goモジュールとして使う
```bash
go get github.com/tenelol/nixar
```

```go
package main

import (
	"log"
	"net/http"

	"github.com/tenelol/nixar/framework"
)

func main() {
	app := framework.NewApp()
	app.Use(framework.Logging())

	app.Get("/", func(ctx *framework.Context) {
		ctx.JSON(http.StatusOK, map[string]any{"hello": "nixar"})
	})

	app.Get("/users/:id", func(ctx *framework.Context) {
		ctx.JSON(http.StatusOK, map[string]string{"id": ctx.Param("id")})
	})

	staticHandler := http.StripPrefix("/static/", framework.Static("static"))
	app.Get("/static/*filePath", framework.WrapHTTPHandler(staticHandler))

	log.Fatal(http.ListenAndServe(":8080", app))
}
```

使えるAPIは次のとおりです。

| API | 内容 |
| --- | --- |
| `app.Get` / `Post` / `Put` / `Delete` / `Handle` | ルートの登録 |
| `app.Use` | ミドルウェアの登録（アプリ全体） |
| `ctx.Param` / `ctx.Query` / `ctx.QueryDefault` | パスパラメータ・クエリの取得 |
| `ctx.JSON` | JSONを返す |
| `ctx.HTMLFile` | HTMLファイルをキャッシュ無効で返す（テンプレートの描画はなし） |
| `framework.Logging` | メソッド・パス・処理時間をログに出すミドルウェア |
| `framework.Static` | キャッシュ無効ヘッダ付きの静的ファイル配信 |
| `framework.WrapHTTPHandler` / `WrapHTTPHandlerFunc` | 標準の `http.Handler` / `http.HandlerFunc` を包む |

### このリポジトリのサンプルサーバ
```bash
nix run        # 起動
nix build      # ビルド
nix develop    # 開発シェル（go, golangci-lint, air, Node.js 22）
```

フラグ:
- `--port`（既定値: `8080`）
- `--pages-dir`（既定値: `apps/simple`）
- `--static-dir`（既定値: `static`）

### NixOS モジュール
```nix
{
  inputs.nixar.url = "github:tenelol/nixar";

  outputs = { self, nixar, nixpkgs, ... }: {
    nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        nixar.nixosModules.nixar
        {
          services.nixar.enable = true;
          services.nixar.port = 8080;
        }
      ];
    };
  };
}
```

オプションは `enable`、`package`、`user`、`group`、`port`、`workingDir`、`extraArgs`、`openFirewall` です。下の「既知の制限」にある作業ディレクトリの問題に注意してください。

## 既知の制限

### フレームワーク
- HTTPメソッドが合わないときも、405 ではなく 404 を返します。
- `HEAD` リクエストは `GET` のルートに一致せず、404 になります。
- ルートは登録順に先頭から調べ、最初に一致したものを使います。たとえば `/users/:id` を `/users/me` より先に登録すると、`/users/me` のハンドラは呼ばれません。
- パス末尾のスラッシュは無視されます（`/users/42/` も `/users/:id` に一致します）。
- ミドルウェアはアプリ全体にしか掛けられません。ルートのグループ化やルート単位の指定はありません。
- リクエストボディの読み取り（JSONのバインドなど）、エラー処理、panic からの復帰の仕組みはありません。
- `Logging()` はステータスコードを記録しません。
- `Static()` は常にキャッシュを無効にします（開発向けの挙動）。また、標準の `http.FileServer` をそのまま使っているため、ディレクトリにアクセスするとファイル一覧が表示されます。
- JSONを返す関数が `ctx.JSON` と `framework.JSON` の2つあり、整理されていません。
- リリースタグがないため、`go get` では日付入りの疑似バージョンになります。

### Nix
- flake は `x86_64-linux` 固定です。
- テンプレートの `go.mod` は、最新ではない少し前の nixar のコミット（`f125699`）を参照しています。
- テンプレートには `flake.lock` がないため、`nix flake init` した時点の `nixos-24.05` が使われます。
- NixOS モジュールは作業ディレクトリ（既定値 `/var/lib/nixar`）を作成しません。別に用意しないと、サービスの起動に失敗する可能性が高いです（実機では未確認）。
- NixOS モジュールの `openFirewall` は既定値が `true` なので、有効にするとポートが開きます。
- 現在は非推奨になっている flake の出力 `defaultPackage` が残っています。

### サンプルサーバ
- `http.ListenAndServe` をタイムアウトの設定なしで呼んでいます。

## リポジトリ構成
- `framework/` フレームワーク本体
- `cmd/server/` サンプルサーバのエントリポイント
- `apps/simple/` サンプルのHTMLとAPIハンドラ
- `static/` サンプルサーバの静的ファイル
- `template/` `nix flake init` 用のテンプレート（Go + Nix flake）

## ライセンス
MIT。詳細は `LICENSE` を参照してください。
