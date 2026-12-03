# medical-image-annotation-pariedolia
A practical guide to medical image annotation and segmentation for healthcare AI teams: label types, quality metrics, formats, and checklists.
# Medical Image Annotation Guide

A practical, open guide to **medical image annotation and segmentation** for healthcare AI teams. It covers label types, quality metrics, file formats, and checklists for building training-ready datasets.

Maintained by [Pareidolia Systems LLP](https://pareidolia.in/), a team that prepares AI-ready medical imaging datasets.

---

## Contents

- [Why annotation quality matters](#why-annotation-quality-matters)
- [Annotation types](#annotation-types)
- [Common modalities](#common-modalities)
- [File formats](#file-formats)
- [Quality metrics](#quality-metrics)
- [Dataset readiness checklist](#dataset-readiness-checklist)
- [How to choose an annotation partner](#how-to-choose-an-annotation-partner)
- [Further reading](#further-reading)
- [Contributing](#contributing)

---

## Why annotation quality matters

A medical imaging model learns only what its labels teach it. Inconsistent masks, missed findings, and unclear label definitions lead to unstable models and poor generalization. Clean, clinically informed annotation is usually the highest-impact improvement for a medical AI project.

## Annotation types

| Type | Used for | Example |
|------|----------|---------|
| Classification label | Image-level finding | Normal vs abnormal chest X-ray |
| Bounding box | Detection | Locating a lung nodule |
| Polygon / mask | Segmentation | Outlining a tumor or organ |
| Keypoint / landmark | Measurement, alignment | Anatomical landmarks |
| 3D volume mask | Volumetric analysis | Brain structures on MRI |

Not sure whether you need classification or segmentation? Read [image classification vs segmentation in medical AI](https://pareidolia.in/what-is-the-difference-between-image-classification-vs-segmentation-in-medical-ai/).

## Common modalities

- X-ray
- CT
- MRI
- Ultrasound
- PET / SPECT
- Digital pathology
- CBCT (dental)
- Angiography (DSA)

## File formats

| Format | Typical use |
|--------|-------------|
| DICOM (`.dcm`) | Clinical source images and metadata |
| NIfTI (`.nii`, `.nii.gz`) | Research and 3D volumes |
| NRRD (`.nrrd`) | 3D volumes and segmentation masks |
| PNG / JPEG | 2D images and exported masks |
| COCO JSON | Detection and instance segmentation |
| CSV / JSON | Labels and metadata |

**Tip:** Always de-identify DICOM files before sharing them outside your organization.

## Quality metrics

| Metric | What it measures |
|--------|------------------|
| Dice coefficient | Overlap between two masks (0 to 1) |
| IoU (Jaccard) | Intersection over union of two masks |
| Hausdorff distance | Largest boundary difference between masks |
| Cohen's kappa | Agreement between two annotators on categories |
| Inter-annotator agreement | Consistency across annotators on the same data |

Learn more: [Inter-annotator agreement in medical imaging](https://pareidolia.in/inter-annotator-agreement-in-medical-imaging/).

## Dataset readiness checklist

- [ ] Clear clinical task and label definitions
- [ ] Written annotation protocol (SOP) with inclusion and exclusion rules
- [ ] Annotators trained on the relevant anatomy and pathology
- [ ] Second-level review by a senior annotator or clinician
- [ ] Inter-annotator agreement measured on a sample
- [ ] Consistent label names (ontology) across the dataset
- [ ] Data de-identified and securely stored
- [ ] Train, validation, and test splits made at the patient level
- [ ] Edge cases and rare findings documented

Not sure where your data stands? See [5 signs your medical imaging dataset needs a quality audit](https://pareidolia.in/5-signs-your-medical-imaging-dataset-needs-a-quality-audit/).

## How to choose an annotation partner

1. Check for real clinical understanding.
2. Look for experience in your modality and specialty.
3. Confirm they can deliver the annotation type you need.
4. Ask how quality is measured and reviewed.
5. Verify data security and compliance practices.
6. Start with a small pilot.
7. Make sure they can scale and communicate clearly.

If you need expert help, see Pareidolia's [medical image annotation services](https://pareidolia.in/annotation-of-medical-images/) and [medical image segmentation services](https://pareidolia.in/medical-image-segmentation/).

## Further reading

- [Medical Image Annotation Services: Use Cases Across Healthcare AI](https://pareidolia.in/medical-image-annotation-services-use-cases-across-healthcare-ai/)
- [Human-in-the-Loop Annotation for Healthcare AI](https://pareidolia.in/human-in-the-loop-annotation-for-healthcare-ai-why-it-still-needs-a-human/)
- [How to Build Training-Ready CBCT Datasets](https://pareidolia.in/how-to-build-training-ready-cbct-datasets-annotation-types-common-challenges-and-best-practices/)
- [Breast Ultrasound Annotation for AI](https://pareidolia.in/breast-ultrasound-annotation-for-ai-what-makes-a-dataset-training-ready/)

## Contributing

Suggestions are welcome. Open an issue or a pull request to add resources, fix errors, or suggest new sections. Please keep contributions factual and non-promotional.

## License

This guide is released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.

## Contact

[Pareidolia Systems LLP](https://pareidolia.in/) · [contact@pareidolia.in](mailto:contact@pareidolia.in) · [Book a free demo](https://pareidolia.in/contact-us/)
