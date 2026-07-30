# Dataset

Dataset nije deo repozitorijuma zbog veličine, autorskih prava i osetljivosti medicinskih snimaka.

Notebook očekuje približno sledeće ulazne fajlove i direktorijume:

```text
dataset/
├── dataset.csv
├── yolov5/
│   ├── images/
│   ├── labels/
│   └── meta.yaml
```

`dataset.csv` mora da sadrži najmanje identifikator pacijenta (`patient_id`) i informaciju potrebnu za povezivanje slike sa anotacijom. Tačan format zavisi od korišćenog dataset-a.

Ne commit-ovati X-ray slike, anotacije, identifikacione podatke, zip arhive ili druge privatne artefakte.
