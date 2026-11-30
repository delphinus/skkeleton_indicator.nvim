# skkeleton\_indicator.nvim

Yet another indicator for [Skkeleton][] and [goda-skk.vim][].

> [!IMPORTANT]
> このリポジトリはアーカイブしました。今後は更新しません。
>
> goda-skk.vim を使っている場合は、goda-skk.vim 本体の state popup (`:help goda-skk-state-popup`) を使ってください。v0.19.0 から、このプラグインと同じようにモードごとに色を付けられます。
>
> Skkeleton で使っている場合も、今のまま動きます。ただし不具合の修正や新しい Neovim への追従はしません。

goda-skk.vim の state popup で、このプラグインに近い表示にする設定の例です。

```lua
vim.api.nvim_set_hl(0, "SkkStateHira", { fg = "#ffffff", bg = "#8b3e2f", bold = true })
vim.api.nvim_set_hl(0, "SkkStateKata", { fg = "#ffffff", bg = "#228b22", bold = true })
local texts = { hira = "ひら", kata = "カタ", hankata = "半ｶﾀ", zenkaku = "全英", abbrev = "abbr" }
vim.fn["goda_skk#state_popup#config"] {
  labels = {
    latin = "英字",
    input = texts,
    ["input:okurinasi"] = texts,
    ["input:okuriari"] = texts,
    henkan = texts,
  },
  highlights = { hira = "SkkStateHira", kata = "SkkStateKata" },
}
vim.fn["goda_skk#state_popup#enable"]()
```

[Skkeleton]: https://github.com/vim-skk/skkeleton

https://github.com/delphinus/skkeleton_indicator.nvim/assets/1239245/54f51c64-aafc-4615-9e7d-ced5489731c3

明るい背景色にも対応しています。

https://github.com/delphinus/skkeleton_indicator.nvim/assets/1239245/4e414ec7-2fdc-4e9c-ac3f-25990e66c7c8

## これは何？

> [!NOTE]
> Skkeleton と goda-skk.vim は Neovim/Vim 両対応ですが、このプラグインは Neovim 専用です。

Skkeleton の状態を入力中に判別しやすいよう、カーソルの側にモードを表示します。AquaSKK にあるようなやつです。

[goda-skk.vim][] にも対応しています。どちらを使っているかは自動で判別します。

[goda-skk.vim]: https://github.com/Shougo/goda-skk.vim

## インストール

> [!WARNING]
> デフォルトブランチ `v2` は Neovim 0.10.0 以降で動作します。もしそれより古いバージョンで動かしたい場合は [`main` ブランチ](https://github.com/delphinus/skkeleton_indicator.nvim/tree/main/)を利用してください。

[lazy.nvim](https://github.com/folke/lazy.nvim) だと以下のように設定します。

```lua
{ "delphinus/skkeleton_indicator.nvim", opts = {} }
```

上記のように設定すれば lazy.nvim が自動的に `setup()` を呼んでくれますが、その他のプラグインマネージャーの場合は明示的に呼んでください。

```lua
require("skkeleton_indicator").setup {}
```

オプションなどは doc を見てください。
