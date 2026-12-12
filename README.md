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
2rfastapi convert ./proj -o ./proj-rfastapi    # 1つ変換 / convert one
2rfastapi auto  ./my-projects -o ./out         # 見つかった全部を変換 / convert everything found
uvicorn run_rfastapi:app --reload              # 変換後 / after conversion
```
RFastAPI は GitHub リリースのホイールで配布(PyPI 未公開): https://github.com/aon-co-jp/RFastAPI/releases 。未導入でも変換後のアプリは素の FastAPI として動きます。
RFastAPI ships as GitHub release wheels (not on PyPI). The converted app also runs as plain FastAPI without it.

## 対応する組み合わせ / Supported combinations (差分試験あり / differentially tested)
| 元 / Source | 変換 / Conversion |
|---|---|
| FastAPI + SQLAlchemy + Pydantic(+ JWT/passlib 等) | コードは無変更、`run_rfastapi.py` を追加。応答が元と一致することを試験 / unchanged code + launcher; responses verified identical |
