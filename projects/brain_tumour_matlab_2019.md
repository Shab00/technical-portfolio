# Detecting Brain Tumours Using MATLAB Image Processing

**Bashaar Dhoot** · BSc Computing & IT · The Open University · 2019

> *This article documents an independent BSc final project completed in 2019. It is presented here as a record of early research, self-directed learning, and iterative software development in an unfamiliar language. The honest limitations of the work are part of the story.*

---

## Table of Contents

1. [Abstract](#abstract)
2. [Introduction & Problem Statement](#introduction--problem-statement)
3. [Background & Related Work](#background--related-work)
4. [System Design](#system-design)
5. [Implementation](#implementation)
6. [Testing](#testing)
7. [Ethical & Legal Considerations](#ethical--legal-considerations)
8. [Results & Evaluation](#results--evaluation)
9. [Project Management Review](#project-management-review)
10. [Reflection & Personal Development](#reflection--personal-development)
11. [References](#references)

---

## Abstract

Brain tumours detected in the early stages carry significantly better treatment outcomes. However, MRI images are highly susceptible to noise and environmental interference, making early-stage detection difficult even for trained clinicians. This project proposes and partially implements a MATLAB application that automates the detection of brain tumours in MRI scans through a pipeline of image pre-processing, filtering, and segmentation techniques. An iterative development lifecycle was followed across two cycles, producing a functional script capable of identifying and bounding late-stage tumours, a connected graphical user interface, and a foundation for incorporating advanced algorithmic functions in future iterations.

---

## Introduction & Problem Statement

According to Cancer Research UK (2014), almost half of all cancer patients are diagnosed too late for treatment to succeed at its highest efficacy. Early detection is therefore not merely a medical preference — it is a survival factor.

MRI (Magnetic Resonance Imaging) scans are the primary diagnostic tool for brain tumour identification. Mid-to-late stage tumours are relatively straightforward for radiographers to locate. The challenge lies in the early stages, where tumours are small, low-contrast, and easily masked by the natural noise present in MRI imagery — including speckle noise, signal interference, and low image contrast.

This project proposes a MATLAB-based software application designed to assist clinicians in detecting tumours at an earlier stage than is currently achievable through unaided visual inspection. The system takes an MRI image as input and returns a processed image highlighting the suspected tumour boundary.

**Core system objectives:**

- Accept MRI image files via a graphical user interface
- Convert the image to greyscale for processing
- Remove noise and environmental interference through filtering
- Apply image pre-processing and segmentation algorithms
- Display the detected tumour boundary on the UI
- Allow the processed image to be downloaded

---

## Background & Related Work

A review of 24 literature sources informed the design decisions in this project. The most significant are summarised below, organised thematically.

### Noise Reduction & Background Subtraction

Patra et al. (2016) addressed the challenge of preserving edge information around tumour boundaries during denoising. Their method combines background subtraction with edge maximisation, implemented in MATLAB. Their approach formed the conceptual basis for the background subtraction stage in this project, though their work pre-dates improvements offered by the MOG (Mixture of Gaussians) and BMOG methods.

Martins et al. (2018) proposed BMOG — a boosted Gaussian Mixture Model — as an enhancement over the standard MOG method for background subtraction. Though designed for video sequences, the underlying approach to adaptive background modelling is transferable to still MRI images and remains a target for future iterations of this project.

Elgammal (2014) provides a comprehensive theoretical treatment of background subtraction across Gaussian and non-parametric models, offering a solid grounding in the mathematical foundations used in this project.

### Image Segmentation

Balafar (2012) demonstrated that Gaussian Mixture Models (GMMs) form the baseline segmentation technique for MRI image analysis, and that selecting the right GMM variant significantly affects diagnostic accuracy. The MathWorks documentation (2019) identifies four practical segmentation approaches available in MATLAB: Otsu's method, K-means clustering, watershed segmentation, and texture filters — each with different trade-offs depending on image characteristics.

Ratan et al. (2009) conducted a direct comparison of these segmentation methods on MRI brain images with tumours at varying intensity levels. Their conclusion was that watershed segmentation produced the best results overall. Saini & Singh (2015) similarly used MATLAB-based data classification for tumour detection with successful outcomes across multiple simulated scans.

### Medical Imaging Context

Khanian et al. (2014) emphasised the importance of quality in medical image denoising, proposing a Perona-Malik model combined with partial differential equations for improved results. Their work reinforced the case for layering multiple filtering techniques — a design principle adopted in this project's processing pipeline.

### Ethical Dimensions

Narayanan & Vallor (2014) make the case that software engineering education must embed ethical reasoning from the outset. For medical applications, the stakes are particularly high: inaccurate outputs can directly affect patient outcomes. Eaton & Kennedy (2007) extend this to broader challenges of oversight, patient consent, and information sharing in new medical technologies — a framework directly applicable to the system developed here.

---

## System Design

### Processing Pipeline

The application follows a sequential image processing pipeline, visualised below:

```
MRI Database → Image Input → Greyscale Conversion → High-Pass Filtering
     → Background Subtraction → Gaussian Filtering → Edge Detection
          → Segmentation → Tumour Boundary Display → Download
```

Each stage serves a distinct purpose:

| Stage | Purpose |
|---|---|
| Greyscale conversion | Reduces colour complexity; normalises pixel values to 0–255 |
| High-pass filtering | Sharpens image, enhances fine detail, removes low-frequency noise |
| Background subtraction | Extracts foreground (tissue with tumour) from background |
| Gaussian filtering | Smooths residual noise while preserving structural features |
| Edge detection | Identifies tumour boundary using gradient-based methods |
| Segmentation | Partitions image into tumour and non-tumour regions |

### Functional Requirements

Gathered in collaboration with a domain expert (a graduate of King's College with medical training), the requirements were formalised as follows:

| Category | Requirement |
|---|---|
| **Users** | Doctors, nurses, radiographers |
| **Hardware** | Dell / Mac desktops |
| **Software** | Windows 7 and above |
| **Input** | `.jpg` or `.png` MRI images |
| **Output** | Processed image with tumour boundary; downloadable file |
| **Performance** | Image processed in reasonable time |
| **Safety** | Output must be diagnostically accurate |
| **Security** | Login-protected access |
| **Usability** | Intuitive navigation; clear before/after comparison |

### User Interface Design

Two interfaces were designed and iterated with user feedback:

**Login UI** — A simple authentication screen ensuring only authorised personnel access patient data.

**Image Processing UI** — A multi-panel interface showing:
- Panel 1: Original MRI scan
- Panel 2: Segmented region (tumour isolated)
- Panel 3: Original image with tumour boundary drawn

A second UI iteration (proposed in Cycle 2) added additional panels to display each intermediate processing step, giving clinicians transparency into how the result was reached.

---

## Implementation

### Cycle 1 — Core Detection Script

The first development cycle produced a standalone MATLAB script capable of identifying and bounding a tumour in a clear MRI image.

#### Step 1 — Image Input & Greyscale Conversion

```matlab
mri = imread('mri1.jpg');
grey = im2bw(mri, 0.7);
label = bwlabel(grey);
```

The image is read from disk and converted to binary using a threshold of `0.7`. Pixels above this threshold are classified as black (tissue); those below as white (background). Each connected region is labelled using `bwlabel()`.

#### Step 2 — Region Analysis

```matlab
stats = regionprops(label, 'Solidity', 'Area');
density = [stats.Solidity];
area = [stats.Area];
```

`regionprops()` measures the solidity and area of each labelled region. Solidity — the ratio of region area to convex hull area — is relatively constant for tumour tissue and provides a reliable discriminating feature.

#### Step 3 — Tumour Identification

```matlab
denseArea = density > 0.5;
maxArea = max(area(denseArea));
tumourLabel = find(area == maxArea);
tumour = ismember(label, tumourLabel);
```

Regions with solidity above `0.5` are classified as high-density. The largest such region is identified as the tumour candidate. `ismember()` constructs a binary mask of the tumour region.

#### Step 4 — Morphological Refinement

```matlab
se = strel('square', 5);
tumour = imdilate(tumour, se);
```

A morphological dilation operation using a 5×5 square structuring element ensures the tumour mask is fully connected and free of small gaps caused by noise.

#### Step 5 — Boundary Detection & Visualisation

```matlab
[B, L] = bwboundaries(tumour, 'noholes');
subplot(1,3,3)
imshow(mri, [])
hold on
for i = 1:length(B)
    plot(B{i}(:,2), B{i}(:,1), 'y', 'linewidth', 1.45)
end
title('Image Processed')
hold off
```

`bwboundaries()` traces the outer boundary of the tumour mask. A `for` loop iterates over each boundary segment, plotting it in yellow over the original MRI image with a line weight of `1.45`.

### Cycle 2 — Advanced Filtering (Research Stage)

The second cycle identified the three algorithmic functions needed to extend the system to early-stage detection:

#### Background Subtraction

```matlab
I = imread('mri.png');
background = imopen(I, strel('disk', 15));
J = imsubtract(I, background);
```

`imopen()` estimates the background using morphological opening with a disk-shaped structuring element. `imsubtract()` removes it, isolating the foreground.

#### 2-D Gaussian Filtering

```matlab
I = imread('mri.jpg');
Iblur = imgaussfilt(I, 2);
```

A Gaussian filter with standard deviation `σ = 2` smooths the image while preserving structural edges — superior to a simple mean filter for MRI data.

#### Edge Detection

```matlab
BW1 = edge(I, 'Canny');
BW2 = edge(I, 'Prewitt');
imshowpair(BW1, BW2, 'montage')
```

Both Canny and Prewitt edge detectors were tested. Canny is generally preferred for MRI due to its noise robustness and superior edge localisation.

> **Note:** These functions were successfully validated in isolation during Cycle 2 but were not fully integrated into the UI application before the submission deadline — an acknowledged limitation discussed in the evaluation.

### Connecting the Script to the UI

The upload button was implemented using MATLAB's `uigetfile()`, restricted to acceptable image formats:

```matlab
[File_Name, Path] = uigetfile({'*.jpg'; '*.png'}, 'Image Selector');

if File_Name == 0
    error('Image not uploaded');
else
    % Load and display image in UIAxes
end
```

The image processing button was linked to the core detection script, passing the uploaded image through the pipeline and rendering the output in the third panel.

---

## Testing

### Unit Testing

Unit tests were written following the MATLAB xUnit framework, as documented by Eddins (2009). Test functions were stored in a separate `my_tests.m` file and executed via:

```matlab
runtests('my_tests.m')
```

Tests covered:
- File format validation (only `.jpg` and `.png` accepted)
- `for` loop boundary tracing behaviour
- Region property measurement correctness

### System Testing

The system was tested against eleven MRI images ranging from large, clearly defined tumours to smaller, noise-affected ones. Key findings:

| Test Image | Tumour Detected | Notes |
|---|---|---|
| Clear scan, large tumour | ✅ Yes | Clean boundary drawn |
| Clear scan, small tumour | ✅ Yes | Boundary slightly imprecise |
| Noisy scan, large tumour | ⚠️ Partial | Could not distinguish tumour from noise artefacts |
| Noisy scan, small tumour | ❌ No | Noise dominated; tumour not isolated |

This confirmed the core limitation: without the background subtraction and Gaussian filtering stages integrated, the system cannot reliably handle early-stage or noisy scans.

---

## Ethical & Legal Considerations

Four ethical categories were identified as critical to the responsible deployment of this system:

### 1. Privacy & Confidentiality
MRI files must not contain identifiable patient information in the image itself. Patient IDs (numeric identifiers rather than names) should be displayed separately in the UI. Access controls must ensure only authorised personnel can view or export images.

### 2. Security
The login UI provides a first layer of protection. Any image downloaded from the system falls under the security responsibility of the receiving system and user — a limitation that should be addressed through audit logging in future versions.

### 3. System Implementation
Images should be cleared from the application's memory between sessions to prevent unauthorised cross-patient viewing. No persistent server-side storage was implemented in this version.

### 4. Data Accuracy
This is the most critical concern. A false negative — the system failing to detect a tumour that is present — could lead a patient to incorrectly believe they are healthy. Any clinical deployment would require:
- Extensive validation across a large, diverse MRI dataset
- A mandatory secondary review by a qualified radiographer
- Clear communication that the tool is assistive, not diagnostic

As Eaton (2007) cautions, new medical technologies must not be deployed until thoroughly examined for risk — a standard this prototype does not yet meet.

---

## Results & Evaluation

### What Was Achieved

- ✅ Functional detection script identifying tumours via solidity-based segmentation
- ✅ MATLAB GUI with upload, processing, and panel display functionality
- ✅ File-type validation restricting uploads to `.jpg` and `.png`
- ✅ Unit test framework established
- ✅ 11 MRI images processed and documented
- ✅ Background subtraction, Gaussian filtering, and edge detection researched and individually validated

### What Was Not Achieved

- ❌ Advanced algorithmic functions not integrated into the UI
- ❌ Download button not implemented
- ❌ Login UI not functional at submission
- ❌ System cannot reliably detect early-stage tumours in noisy scans

### Honest Assessment

The system detects late-stage tumours in clear MRI scans reliably. The gap between this and the original specification — early-stage detection in noisy images — is significant. This gap stems from the time cost of learning MATLAB from scratch, underestimating the complexity of integrating multiple algorithmic functions, and work schedule constraints during the development period.

---

## Project Management Review

The project followed a two-cycle iterative lifecycle. Against the standard review questions:

| Question | Assessment |
|---|---|
| Delivered to schedule? | No — several subtasks were deferred to a planned third cycle |
| Risks controlled? | Partially — high-impact risks (algorithmic functions) were identified but not fully mitigated |
| Issues resolved? | The core detection script was resolved; UI integration was not |
| Changes managed? | Yes — all UI changes were driven by user feedback and documented |
| Project on track? | Yes, if additional cycles are assumed |

The iterative model was the right choice for this project. Without it, the ability to refine, revisit, and build incrementally would have been lost — and the final submission would likely have been less complete.

---

## Reflection & Personal Development

This project was the first time I had used MATLAB for any purpose. Starting from basic syntax exercises (Darve & Le, 2008) through to a multi-function image processing application in under nine months was a significant learning arc.

**Skills developed:**

- MATLAB programming — from syntax basics to image processing toolbox functions
- Project planning — Gantt charts, risk assessment, iterative scheduling
- Requirements gathering — structured interviews with a domain expert
- Technical writing — documenting design decisions, test results, and literature reviews
- Medical imaging concepts — MRI noise characteristics, tumour properties, image segmentation

**What I would do differently:**

Scope the algorithmic integration earlier and more conservatively. The decision to plan background subtraction, Gaussian filtering, and edge detection for Cycle 2 without building any of them in Cycle 1 created a fragile dependency. A better approach would have been to implement one algorithm per cycle, even in simplified form, so that each iteration delivered a testable improvement.

The honest limitations in this project — the incomplete integration, the remaining bugs, the gap between promise and delivery — are themselves instructive. Software development rarely delivers everything planned. What matters is the quality of reasoning, the transparency of evaluation, and the identification of a credible path forward.

---

## References

Balafar, M.A. (2012). Gaussian mixture model based segmentation methods for brain MRI images. *Springer Science+Business Media B.V.*

Cancer Research UK (2014). *Almost half of cancer patients diagnosed too late.* [online] Available at: www.cancerresearchuk.org

Darve, E. & Le, H. (2009). *MATLAB Workbook CME 102.* Stanford University.

Eaton, M.L. & Kennedy, D. (2007). *Innovation in Medical Technology: Ethical Issues and Challenges.* Baltimore: Johns Hopkins University Press.

Eddins, S.L. (2009). Automated software testing for MATLAB. *Computing in Science & Engineering*, IEEE, 11(6), pp. 48–55.

Elgammal, A. (2014). *Background Subtraction: Theory and Practice.* Morgan & Claypool, Synthesis Lectures on Computer Vision.

Khanian, M., Feizi, A. & Davari, A. (2014). An optimal partial differential equations-based stopping criterion for medical image denoising. *J Med Signals Sens*, 4(1), pp. 72–83.

Martins, I., Carvalho, P., Corte-Real, L. & Alba-Castro, J.L. (2018). BMOG: boosted Gaussian Mixture Model with controlled complexity for background subtraction. *Pattern Analysis and Applications*, 21(3), pp. 641–654.

MathWorks (2019). *Getting started with image processing toolbox.* [online] Available at: uk.mathworks.com

Narayanan, A. & Vallor, S. (2014). Why software engineering courses should include ethics coverage. *Communications of the ACM*, 57(3), pp. 23–25.

Patra, K.C., Panigrahi, M., Mahapatra, S.K. & Samantaray, M. (2016). An enhanced BE-GGMM-EI algorithm for medical image denoising. *IEEE.*

Ratan, R., Sharma, S. & Sharma, S.K. (2009). Brain tumor detection based on multi-parameter MRI image analysis. *CGST-GVIP Journal*, 9(III).

Reitsma, A.M. (2007). The ethics of medical progress. *Nature Medicine*, 13(6), p. 665.

Saini, P.K. & Singh, M. (2015). Brain tumour detection in medical imaging using MATLAB. *International Research Journal of Engineering and Technology*, 2(2).

---

*BSc project submitted 2019. Repository maintained as a portfolio record.*
