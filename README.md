> Latest translations / 翻訳の最新版: [0-LATEST-TRANSLATIONS.md](0-LATEST-TRANSLATIONS.md)

# 2RFastAPI

**日本語**: Flask・Django(DRF を含む)・FastAPI で組まれたプロジェクトを、使っているライブラリの組み合わせ(SQLAlchemy・marshmallow・JWT・DRF・Flask-Login など)ごと **RFastAPI**(FastAPI 互換・Rust 高速化、`rfastapi.accelerate(app)`)へ自動変換するツール。Flask / Django の変換は [2FastAPI](https://github.com/aon-co-jp/2FastAPI) を土台にし、FastAPI のプロジェクトはコードを変えずに `run_rfastapi.py`(RFastAPI が無ければ素の FastAPI として動く)を足します。
**English**: Converts Flask, Django (incl. DRF) and FastAPI projects, in many library combinations (SQLAlchemy, marshmallow, JWT, DRF, Flask-Login ...), to **RFastAPI** (FastAPI-compatible, Rust-accelerated, `rfastapi.accelerate(app)`). Flask / Django conversion builds on [2FastAPI](https://github.com/aon-co-jp/2FastAPI); FastAPI projects keep their code and get a `run_rfastapi.py` launcher (plain FastAPI behaviour when RFastAPI is absent).

- 紹介・ダウンロード: https://easy-web.tokyo/2RFastAPI ・ デモ: https://easy-web.tokyo/2RFastAPI/demo/
- ライセンス / License: MIT

## 使い方 / Usage
```bash
pip install "tofastapi @ git+https://github.com/aon-co-jp/2FastAPI.git" .
2rfastapi scan  ./my-projects                  # Flask / Django / FastAPI を探す(ライブラリも表示) / list projects and libraries
