# Bone Fracture Detection - Faster R-CNN and YOLOv8

Portfolio repozitorijum za eksperimentalnu detekciju preloma kostiju na X-ray snimcima korišćenjem modela **Faster R-CNN** i **YOLOv8**.

## Pregled

YOLOv8 pipeline u notebook-u obuhvata:

1. preuzimanje i raspakivanje dataset-a;
2. organizaciju slika i YOLO anotacija;
3. podelu na train/validation/test skup po `patient_id` grupama;
4. izdvajanje klase `fracture` i njeno mapiranje na jedinu klasu `0`;
5. vizuelnu proveru anotacija;
6. augmentaciju X-ray slika promenom osvetljenja i kontrasta;
7. trening modela `yolov8n.pt`;
8. demonstraciju detekcije na test slici uz prikaz ground-truth i predikcija.

Faster R-CNN notebook dodaje COCO-format pipeline sa automatskim brojem klasa, validacijom bounding box koordinata, contiguous label mapiranjem i CPU/GPU kompatibilnim checkpoint učitavanjem.

## Struktura repozitorijuma

```text
.
├── data/
│   └── README.md
├── docs/
│   └── experiment.md
├── notebooks/
│   ├── README.md
│   ├── FasterRCNN-training.ipynb
│   ├── FasterRCNN-training-beta.ipynb
│   └── YOLOv8-training.ipynb
├── runs/                 # lokalni rezultati treninga, nije za commit
├── weights/              # lokalni model weights, nije za commit
├── .gitignore
├── requirements.txt
└── README.md
```

## Zahtevi

- Python 3.10+
- NVIDIA GPU i CUDA preporučeni za trening
- Google Colab ili lokalno Jupyter okruženje
- dataset sa YOLO anotacijama i metapodacima o pacijentima

Instalacija Python paketa:

```bash
pip install -r requirements.txt
```

Za GPU instalaciju PyTorch-a koristiti komandu sa [zvanične PyTorch stranice](https://pytorch.org/get-started/locally/) koja odgovara lokalnoj CUDA verziji.

## Pokretanje

Najjednostavnije je otvoriti notebook-e u Google Colab-u i izvršiti ćelije redom. YOLOv8 notebook očekuje `/content/dataset` i Google Drive, dok Faster R-CNN notebook očekuje COCO strukturu sa `train`, `valid` i `_annotations.coco.json` fajlovima.

Pre pokretanja proveriti sledeće:

- da je dataset dostupan i da link za preuzimanje ima odgovarajuće dozvole;
- da su slike i anotacije u očekivanoj strukturi;
- da `dataset.csv` sadrži kolonu `patient_id`;
- da je `meta.yaml` podešen na jednu klasu `fracture`;
- da su Google Drive putanje u završnoj inferenciji prilagođene sopstvenom okruženju.
- da `PROJECT_ROOT`, `TRAIN_DIR` i `VAL_DIR` u Faster R-CNN notebook-u odgovaraju stvarnom dataset-u.

## Trening konfiguracija

Eksperiment iz notebook-a koristi sledeće ključne parametre:

| Parametar | Vrednost |
|---|---:|
| Model | `yolov8n.pt` |
| Epochs | `100` |
| Patience | `50` |
| Image size | `640` |
| Batch size | `64` |
| Optimizer | `SGD` |
| Initial learning rate | `0.01` |
| Device | `CUDA:0` |
| Detection classes | `1` (`fracture`) |

## Reproduktivnost i ograničenja

Notebook predstavlja istraživački eksperiment, a ne gotov klinički alat. Rezultati zavise od konkretne verzije dataset-a, podele podataka, GPU okruženja i verzija biblioteka. Dataset, model weights, Google Drive sadržaj i privatni medicinski podaci nisu deo ovog repozitorijuma.

Posebno je važno da se split radi po pacijentu, kako isti pacijent ne bi dospeo u više skupova i time izazvao data leakage.

## Status rezultata

Ovaj repozitorijum sadrži pipeline i notebook. Konačne metrike (`mAP50`, `mAP50-95`, precision, recall) treba dodati nakon što se u repozitorijum uključe provereni rezultati eksperimenta.

## Modeli

| Model | Notebook | Dataset format |
|---|---|---|
| YOLOv8 | `notebooks/YOLOv8-training.ipynb` | YOLO labels |
| Faster R-CNN | `notebooks/FasterRCNN-training.ipynb` | COCO JSON |

`FasterRCNN-training-beta.ipynb` čuva početnu beta verziju. Aktivna, popravljena verzija je `FasterRCNN-training.ipynb`.

## Citiranje

Ako se ovaj kod koristi u radu ili publikaciji, navedite autora, naslov diplomskog rada i datum pristupa repozitorijumu.
