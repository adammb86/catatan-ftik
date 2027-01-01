# catatan-ftik

Project percobaan (jangan di-clone).

> Repo ini dipakai untuk percobaan dan isinya bisa berubah sewaktu-waktu. Mohon tidak di-clone.

## Isi proyek

- `notebooks/modul01.ipynb`: catatan modul 1 Python dari Netacad, ditambah percobaan mengunduh dataset Play Tennis dari Kaggle dan membacanya dengan pandas
- `pyproject.toml`, `uv.lock`: daftar library yang dipakai, yaitu JupyterLab, kagglehub, dan pandas

## Cara melihat

Notebook bisa langsung dibaca di GitHub tanpa memasang apa pun.

Pemilik repo bisa menjalankannya dengan [uv](https://docs.astral.sh/uv/) dan Python 3.12.13 atau lebih baru:

```bash
uv sync
uv run jupyter lab
```
