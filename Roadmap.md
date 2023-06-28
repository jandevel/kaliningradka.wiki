# Roadmap
## Concept
### Definition of done
- **Business task is defined**
- **Roadmap is defined**
- **Images are downloaded**

## PoC
### Definition of done
- **Several newspaper issues from different years have been recognized**
- **The splitting of newspaper issues into articles has been tested**

### Data
- Three datasets (train, val, test) have been identified from the data

### OCR
- Libraries for OCR have been researched
- Various OCR libraries have been tested:
  - [EasyOCR](https://github.com/JaidedAI/EasyOCR)
  - [mmOCR](https://github.com/open-mmlab/mmocr)
  - [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
  - Tesseract (Tesserocr)
  - Yandex Vision (Trial)
  - ABBYY Cloud OCR SDK
  - OmniPage
  - AWS Textract
  - GoogleVision
  - [docTR](https://mindee.github.io/doctr/)
- OCR metrics have been researched
- OCR metrics have been selected
- Test OCR annotation has been made (Label Studio)
- The quality of OCR on the used libraries has been evaluated
- A library for recognition has been selected. Criteria:
  - Understands Russian language
  - Best quality
  - Ability to fine-tune

### Document Layout Analysis (DLA)
- Possible approaches for this task have been researched
- Test annotation has been made (Label Studio)
- A task for annotation has been placed on Toloka
- Various approaches have been tested:
  - OpenCV
- DLA metrics have been researched
- DLA metrics have been selected
- The quality of DLA on different approaches has been evaluated
- An approach for solving the task has been selected. Criteria:
  - Best quality
  - Ability to fine-tune

### Infrastructure
- MLOps have been deployed (MLFlow, WandB)

## MVP
### Definition of done
- **All newspaper issues have been recognized**
- **All newspaper issues have been split into articles**
- **Metadata from newspaper issues and articles have been extracted**
- **Alpha version of the website**
  - **Archive navigation - UI (year, issue, date)**
  - **Simple site search has been implemented**

### Data
- It has been validated that the metadata corresponds to file names

### OCR
- A task for markup has been placed on Toloka
- The OCR model has been fine-tuned

### Document Layout Analysis (DLA)
- The data has been additionally annotated
- The DLA model has been fine-tuned

### UI
- A newspaper catalog has been implemented
- Archive navigation has been implemented (year, issue, date)
- Simple search has been implemented

### Infrastructure
- Cloud has been selected
- Database for newspapers has been selected
- Everything has been deployed to the cloud

### Development
- Unit tests
- CI/CD has been implemented

### Documentation
- License has been selected
- Project description has been made in README.md

## Version 1
### Definition of done
- **Implementation of relevant articles to the opened article**
- **Article categorization - I (automatic assignment of keywords)**
- **Defect indicator has been implemented**

## Version 2
### Definition of done
- **Semantic search has been added**

## Version 3
### Definition of done
- **Article categorization - II (automatic assignment of topics)**
- **Brief summaries of articles have been added**
