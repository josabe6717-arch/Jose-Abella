from lab_translator import parse_lab_results, translate_lab_report


def test_parse_lab_results():
    sample = """
Glucosa 110 mg/dL (70-99)
Colesterol total 210 mg/dL (125-200)
HDL 45 mg/dL (40-60)
LDL 135 mg/dL (0-130)
Triglicéridos 160 mg/dL (0-150)
Hemoglobina 14.2 g/dL (13.5-17.5)
"""
    results = parse_lab_results(sample)
    assert len(results) == 6, f"Se esperaban 6 resultados, se obtuvieron {len(results)}"
    assert any(r.name.lower().startswith("glucosa") and r.status == "alto" for r in results)
    assert any(r.name.lower().startswith("ldl") and r.status == "alto" for r in results)
    assert any(r.name.lower().startswith("hdL".lower()) for r in results)


def test_translate_lab_report():
    sample = """
Glucosa 110 mg/dL (70-99)
Creatinina 0.9 mg/dL (0.6-1.2)
TSH 2.5 uIU/mL (0.4-4.0)
"""
    summary = translate_lab_report(sample)
    assert "Glucosa" in summary
    assert "alto" in summary
    assert "Creatinina" in summary
    assert "normal" in summary


if __name__ == "__main__":
    test_parse_lab_results()
    test_translate_lab_report()
    print("Todos los tests pasaron correctamente.")
