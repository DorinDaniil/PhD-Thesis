# PhD-Thesis

[![Dissertation](https://img.shields.io/badge/Dissertation-PDF%2FA--1b-b31b1b?style=for-the-badge&logo=bookstack&logoColor=white)](pdf/dissertation.pdf)
[![Synopsis](https://img.shields.io/badge/Synopsis-PDF%2FA--1b-1f6feb?style=for-the-badge&logo=readme&logoColor=white)](pdf/synopsis.pdf)
[![Slides](https://img.shields.io/badge/Slides-PDF-2ea44f?style=for-the-badge&logo=latex&logoColor=white)](slides/main.pdf)

**Author:** Daniil Dorin

**Advisor:** Andrey Grabovoy, PhD

> [!WARNING]
> **Status:** Draft

## Abstract

В диссертации исследуется задача декодирования: по многоканальному сигналу высокой размерности требуется восстановить породивший его внешний стимул при ограниченном объеме выборки. Предложены метод оценки лага сигнала по ошибке авторегрессионного прогноза сигнала по стимулу, метод классификации многоканальных временных рядов на основе масок активности классов и проекции ковариационных матриц на касательное пространство риманова многообразия, а также мультимодальная архитектура реконструкции стимула по двум синхронно регистрируемым сигналам с контрастивным выравниванием представлений и двухстадийной диффузионной генерацией. Для касательных признаков доказаны инвариантность к невырожденному преобразованию каналов, двусторонняя оценка искажения расстояний с неулучшаемой константой и оценка ошибки выборочной ковариации. Вычислительные эксперименты проведены на данных фМРТ и ЭЭГ.

## Structure

- `dissertation/` — текст диссертации (`main.tex`)
- `synopsis/` — автореферат (`main.tex`)
- `slides/` — слайды предзащиты (`main.tex`, рисунки в `figs/`, собранный `main.pdf`)
- `pdf/` — диссертация (`dissertation.pdf`) и автореферат (`synopsis.pdf`) в формате PDF/A-1b
- `common/` — общие данные и настройки (`data.tex` — сведения об авторе и теме, `characteristic.tex` — общая характеристика работы, `concl.tex` — заключение)
- `biblio/` — библиография (`author.bib` — публикации автора, `external.bib` — внешние источники)
- `images/` — иллюстрации

## Citation

```bibtex
@thesis{dorin_phd_thesis,
  author      = {Дорин, Даниил Дмитриевич},
  title       = {Пространственно-временные методы декодирования сигналов высокой размерности в условиях ограниченного объема выборки},
  type        = {Диссертация на соискание учёной степени кандидата физико-математических наук},
  institution = {Московский физико-технический институт (национальный исследовательский университет)},
  location    = {Москва},
  year        = {2027},
  langid      = {russian},
  url         = {https://github.com/DorinDaniil/PhD-Thesis}
}
```
