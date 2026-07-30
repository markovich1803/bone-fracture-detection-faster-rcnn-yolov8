# Notebook

`YOLOv8-training.ipynb` je glavni eksperimentalni artefakt projekta.

`FasterRCNN-training.ipynb` je očišćena i popravljena Faster R-CNN implementacija. `FasterRCNN-training-beta.ipynb` čuva originalnu beta verziju radi poređenja.

## Pokretanje u Google Colab-u

1. Otvoriti notebook u Colab-u.
2. Izabrati GPU runtime.
3. Proveriti link za preuzimanje dataset-a i Google Drive mount.
4. Pokrenuti ćelije redom, od pripreme dataset-a do inferencije.
5. Sačuvati `best.pt`, plots i metrike van Git repozitorijuma ili u odvojenom artifact storage-u.

Notebook koristi apsolutne Colab putanje (`/content/...`) i Google Drive putanje. Za lokalno pokretanje potrebno ih je zameniti lokalnim putanjama.

Faster R-CNN notebook koristi COCO anotacije i automatski određuje broj klasa iz JSON fajla. U odnosu na beta kod rešeni su hardkodovani broj klasa, pomešane train/valid/test putanje, zastareli `pretrained=True` API i forsiranje CUDA uređaja pri učitavanju.
