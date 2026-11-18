# TDT-Builder-Tool

Transforma a planilha Excel de pontos de uma subestação no arquivo **TDT** do
EcoStruxure ADMS (DNP3 / IEC 104).

O pipeline é determinístico, com embeddings como apoio, e foi feito para dar
**certeza no sinal sem falsos positivos**. O diagrama completo está em
[`docs/Pipeline-projetoTDT v2.svg`](docs/Pipeline-projetoTDT%20v2.svg).

## Instalação

Requer Python 3.11 ou superior.

```bash
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[ui,dev]"
```

## Uso

```bash
tdt-ui            # interface desktop (PySide6)
tdt --help        # linha de comando
```

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `src/tdt/` | Pipeline: normalização, análise, scoring, matchers, dados |
| `src/tdt/ui/` | Interface desktop (PySide6) |
| `tests/` | Testes unitários (pytest), um `test_*.py` por módulo |
| `bench/` | Benchmark de matching e gates de regressão com TDTs reais |
| `scripts/` | Utilitários de calibração, treino e enriquecimento |
| `docs/` | Specs, templates (DNP3/IEC 104), listas de entrada e pontos padrão ADMS |

## Verificação

```bash
python -m pytest -q                              # suíte completa
PYTHONPATH=src python bench/benchmark.py         # qualidade de matching
PYTHONPATH=src python -m bench.regressao         # regressão por sinal real
```

## Para contribuir

Leia [`AGENTS.md`](AGENTS.md) (contratos por pasta) e [`CLAUDE.md`](CLAUDE.md)
(regras de não-regressão) antes de alterar o código.

## Licença

MIT. Veja [`LICENSE`](LICENSE).
