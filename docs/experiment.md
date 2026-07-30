# Eksperimentalna metodologija

## Problem

Cilj je detekcija oblasti preloma na X-ray snimcima. Problem je formulisan kao object detection sa jednom ciljnom klasom: `fracture`.

## Priprema podataka

Pipeline raspakuje dataset, organizuje slike i YOLO anotacije, a zatim zadržava samo anotacije koje pripadaju klasi preloma. Originalni identifikator klase se mapira na `0`, što je potrebno za single-class YOLO trening.

Podela se radi pomoću `GroupShuffleSplit`, gde je `patient_id` grupa. Prvo se izdvaja 70% za trening, a preostalih 30% se dalje deli na validation i test, približno u odnosu 20%/10% ukupnog skupa.

## Augmentacija

Za X-ray slike koristi se normalizacija intenziteta zasnovana na percentilima i augmentacija osvetljenja/kontrasta. Geometrijske transformacije nisu primenjene u glavnoj konfiguraciji, kako se ne bi nepotrebno menjala anatomska struktura i pozicija anotacija.

## Model i trening

Koristi se pretreniran `YOLOv8n` model sa jednom klasom. Trening je podešen na 100 epoha, uz early stopping patience 50, ulaznu rezoluciju 640 i SGD optimizer. Detaljna komanda nalazi se u ćeliji za trening notebook-a.

## Evaluacija

Završna ćelija prikazuje ground-truth anotacije i predikcije na nasumičnoj test slici pri confidence pragu `0.5`. Za formalno poređenje eksperimenata potrebno je sačuvati i prijaviti precision, recall, mAP@0.5 i mAP@0.5:0.95 iz Ultralytics validacionog izlaza.

## Napomene

- Vizuelna demonstracija jedne slike nije zamena za evaluaciju na celom test skupu.
- Split po pacijentu je obavezan radi sprečavanja data leakage-a.
- Reprodukcija zahteva isti dataset, verzije biblioteka i odgovarajuće GPU okruženje.
- Model nije validiran za kliničku upotrebu.

## Faster R-CNN varijanta

Faster R-CNN koristi COCO JSON anotacije i `fasterrcnn_mobilenet_v3_large_fpn` sa pretreniranom težinom. Dataset wrapper konvertuje COCO format `[x, y, width, height]` u `[x_min, y_min, x_max, y_max]`, uklanja nevažeće kutije i preslikava category ID vrednosti u kontinuirane labele koje torchvision očekuje.

U odnosu na početnu beta verziju, aktivni notebook više ne koristi pogrešno ime ResNet-50, ne hardkoduje `num_classes=10`, ne učitava checkpoint isključivo na CUDA uređaj i čuva kompletan checkpoint zajedno sa mapom klasa. Preview inferencije je namenjen samo za vizuelnu proveru; formalnu evaluaciju treba uraditi na celom test skupu.
