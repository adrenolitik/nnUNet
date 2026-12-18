# nnU-Net

nnU-Net — это фреймворк семантической сегментации, который автоматически адаптирует свой конвейер к набору данных. Он анализирует обучающие данные, создаёт отпечаток датасета, конфигурирует подходящие варианты U-Net и предоставляет полный рабочий процесс от предобработки до обучения, выбора модели и инференса.

Он в первую очередь предназначен для контролируемой биомедицинской сегментации изображений, но также хорошо работает в качестве сильной базовой линии и фреймворка для разработки исследователями новых методов сегментации.

Если вы ищете nnU-Net v1, используйте [ветку v1](https://github.com/MIC-DKFZ/nnUNet/tree/nnunetv1). Если вы мигрируете с v1, начните с [краткого руководства по миграции](documentation/tldr_migration_guide_from_v1.md).

![Обзор nnU-Net](documentation/assets/nnU-Net_overview.png)

## Начало работы

- Первоначальная настройка: [Установка и настройка](documentation/getting-started/installation-and-setup.md)
- Первый запуск на своих данных: [Начало работы](documentation/getting-started/README.md)
- Задачи: [Практические руководства](documentation/how-to/README.md)
- Форматы, команды и детали конфигурации: [Справочник](documentation/reference/README.md)
- Концепции и обоснование: [Объяснение](documentation/explanation/README.md)

## Быстрая установка

Сначала установите PyTorch для вашего оборудования, затем установите nnU-Net:

```bash
pip install nnunetv2
```

Для полной настройки, включая `nnUNet_raw`, `nnUNet_preprocessed` и `nnUNet_results`, см. [Установку и настройку](documentation/getting-started/installation-and-setup.md).

## Документация

Начните с [главной страницы документации](documentation/README.md).

Полезные точки входа:

- Новые пользователи: [Начало работы](documentation/getting-started/README.md)
- Подготовка датасета: [Подготовка датасета](documentation/how-to/prepare-a-dataset.md)
- Рабочий процесс обучения: [Обучение моделей](documentation/how-to/train-models.md)
- Рабочий процесс инференса: [Запуск инференса](documentation/how-to/run-inference.md)
- Рекомендуемые пресеты резидуальных энкодеров: [Residual Encoder Presets в nnU-Net](documentation/resenc_presets.md)
- Дообучение из чекпойнтов nnssl: [Дообучение из чекпойнтов nnssl](documentation/finetuning_from_nnssl_checkpoints.md)
- Участие в разработке: [CONTRIBUTING.md](CONTRIBUTING.md)

## Область применения

nnU-Net создан для контролируемой семантической сегментации. Он поддерживает 2D и 3D данные, произвольные определения каналов, множественные форматы изображений и адаптацию предобработки и конфигурации сети под конкретный датасет.

Он особенно хорошо работает в условиях обучения с нуля, таких как биомедицинские датасеты, датасеты челленджей и нестандартные задачи визуализации, где готовые предобученные модели на естественных изображениях часто не подходят.

Для краткого обзора дизайна см. [Как работает nnU-Net](documentation/explanation/how-nnunet-works.md).

## Цитирование

При использовании nnU-Net просьба ссылаться на следующую статью:

```text
Isensee, F., Jaeger, P. F., Kohl, S. A., Petersen, J., & Maier-Hein, K. H. (2021).
nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation.
Nature Methods, 18(2), 203-211.
```

Дополнительные недавние работы по резидуальным энкодерам пресетам и бенчмаркингу:

- [nnU-Net Revisited: A Call for Rigorous Validation in 3D Medical Image Segmentation](https://arxiv.org/pdf/2404.09556.pdf)

## Примечания к проекту

- nnU-Net v2 — это полная переработка оригинального nnU-Net с улучшенной структурой кода и расширяемостью.
- Не каждый датасет создаёт каждую конфигурацию. Например, каскад генерируется только тогда, когда характеристики датасета это оправдывают.
- Подробные исторические изменения суммированы в [Что нового в v2?](documentation/changelog.md).

# Благодарности
<img src="documentation/assets/HI_Logo.png" height="100px" />

<img src="documentation/assets/dkfz_logo.png" height="100px" />

nnU-Net разрабатывается и поддерживается Лабораторией прикладного компьютерного зрения (ACVL) [Helmholtz Imaging](http://helmholtz-imaging.de)
и [Отделом медицинских вычислительных технологий](https://www.dkfz.de/en/mic/index.php) в
[Немецком онкологическом исследовательском центре (DKFZ)](https://www.dkfz.de/en/index.html).