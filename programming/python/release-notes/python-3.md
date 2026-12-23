---
layout: default-layout
title: Release Notes v3.x - Dynamsoft Capture Vision Bundle Python Edition
description: Release notes for Dynamsoft Capture Vision Bundle Python Edition v3.x, detailing new features, API changes, and bug fixes across all v3 releases.
keywords: release notes, python
needGenerateH3Content: false
---

# Release Notes for Python Edition - 3.x

## 3.6.6000 (11/26/2026)

### New

- Added [`is_inverted()`]({{ site.dbr_python_api }}barcode-result-item.html#is_inverted) to `BarcodeResultItem` and [`DecodedBarcodeElement`]({{ site.dbr_python_api }}decoded-barcode-element.html#is_inverted) to expose the decoded barcode's color inversion status.
- Added support for Python 3.15.

### Improved

- Improved decoding performance for 1D barcodes with perspective distortion.

### Fixed

- Fixed various minor bugs and improved overall stability.

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.

## 3.6.5000 (10/29/2026)

### Fixed

- Fixed multiple crashes caused by invalid input data.

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.

## 3.6.4000 (10/15/2026)

### Improved

- Improved GS1 Composite decoding success rate in challenging black-on-dark-background scenarios.
- Improved passport front-side document extraction accuracy.

### Fixed

- Refined descriptions for `EC_LICENSE_WARNING` to improve diagnostic clarity.
- Fixed a crash in `capture()` when input byte data cannot be parsed.
- Fixed an angle calculation issue during postal code processing.
- Fixed an issue in the Code Parser module where the Field Name property might be missing in certain South African driver's license processing scenarios.

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.


## 3.6.3000 (08/20/2026)

### Improved

- Improved localization stability for GS1 DataBar Stacked barcodes when the bars are short.

### Fixed

- Fixed an issue where MicroPDF417 decoding results did not match the expected output.

- Fixed a hang that could occur during multi-threaded processing.

- Fixed hangs and crashes that could occur with certain input images and templates.

- Fixed a crash that could occur during initialization on Linux ARM64.

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.


## 3.6.1000 (07/23/2026)

### Highlights

#### Multimodal PDF Content Extraction

- **New PDF Reading Mode** - Added [`PDFRM_MULTIMODAL`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html) to [`PDFReadingMode`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html), now the default for [`PDFReadingParameter`]({{ site.dcvb_python_api }}core/basic-classes/pdf-reading-parameter.html). It extracts vector graphics, text content, and embedded images from PDF files, enabling stronger barcode reading performance in multimodal PDF scenarios.
- **Performance Behavior Update** - Compared with full-page raster rendering, [`PDFRM_MULTIMODAL`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html) usually improves speed by avoiding unnecessary rendering of irrelevant regions.

#### Multi-Threaded Barcode Decoding

- **Get results sooner with parallel processing** - Barcode decoding now uses a breadth-first strategy that decomposes a single DBR Task into one Localization Work and one or more Decoding Works. This improves thread utilization and reduces the chance that a slow `DeblurMode` attempt blocks other faster decoding attempts, helping valid results come back sooner.

#### DataMatrix Color Inversion Detection

- **Handle normal and inverted DataMatrix more efficiently** - Added [`AutoDetectColorInversion`]({{ site.dcvb_parameters_reference }}barcode-format-specification/auto-detect-color-inversion.html) to automatically handle both normal and inverted DataMatrix barcodes. Instead of processing the whole image twice, the SDK applies dual-polarity handling only to localized DataMatrix regions, which makes processing faster in dual-polarity scenarios.

#### Barcode Layout Analysis

- **Decode dense grid barcodes more completely** - Added [`LayoutAnalyzer`]({{ site.dcvb_python_api }}utility/layout-analyzer.html) to organize barcode locations into logical line or matrix layouts and infer unrecognized barcode regions when gaps exist, enabling workflows such as fast first-pass decoding, missing-region inference, and targeted second-pass decoding on dense N*M barcode layouts.

#### Cross-Version License Support

- **Use a single license across SDK versions** - Full License 1.0 keys (starting with "f") that are non-perpetual are no longer version-checked, so the same key can be used across SDK versions without reactivation.

#### Text Line Orientation Detection

- **Improved handling of rotated text lines** - Added [`OrientationDetectionModes`]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/orientation-detection-modes.html) to detect text line orientation and correct it for further processing. Two modes are available: `ODM_SPATIAL_REFERENCES` and `ODM_CHARS_ORIENTATION_NEURAL_NETWORK`.
- **Current limitations** - This capability is currently effective only in MRZ scenarios and supports only upright and upside-down text lines (0 degrees and 180 degrees). It does not yet handle 90 degrees, 270 degrees, or arbitrary rotation angles.

### New

- Added [`PDFRM_MULTIMODAL`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html) value to [`PDFReadingMode`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html) enumeration for multimodal PDF content extraction.

- Added [`AutoDetectColorInversion`]({{ site.dcvb_parameters_reference }}barcode-format-specification/auto-detect-color-inversion.html) parameter for `BarcodeFormatSpecification` to support automatic color-inversion detection for DataMatrix barcodes.

- Added a new overload of [`capture_multi_pages()`]({{ site.dcvb_python_api }}capture-vision-router/single-file-processing.html#capture_multi_pages) that accepts a [`FileFetcher`]({{ site.dcvb_python_api }}utility/file-fetcher.html) parameter for more flexible file input handling.

- Added [`LayoutAnalyzer`]({{ site.dcvb_python_api }}utility/layout-analyzer.html) class with [`analyze()`]({{ site.dcvb_python_api }}utility/layout-analyzer.html#analyze) static method for quadrilateral layout analysis.

- Added [`LayoutPattern`]({{ site.dcvb_python_api }}utility/enum-layout-pattern.html) enumeration with values `LP_UNKNOWN`, `LP_LINES`, and `LP_MATRIX`.

- Added [`LayoutElementSource`]({{ site.dcvb_python_api }}utility/enum-layout-element-source.html) enumeration with values `LES_NONE`, `LES_INPUT`, and `LES_INFERRED`.

- Added [`MeasureUnit`]({{ site.dcvb_python_api }}core/enum-measure-unit.html) enumeration with values `MU_PIXEL` and `MU_PERCENTAGE`.

- Added structures [`LayoutAxis`]({{ site.dcvb_python_api }}utility/layout-axis.html), [`LayoutAnalysisParameter`]({{ site.dcvb_python_api }}utility/layout-analysis-parameter.html), [`LayoutElement`]({{ site.dcvb_python_api }}utility/layout-element.html), and [`LayoutAnalysisResult`]({{ site.dcvb_python_api }}utility/layout-analysis-result.html) for layout analysis configuration and results.

- Added a new `GridBarcodeScanner` sample (with `sample_grid.png`) to demonstrate how to use [`LayoutAnalyzer`]({{ site.dcvb_python_api }}utility/layout-analyzer.html) for barcode grid layout detection and logical row/column mapping.

- Added [`OrientationDetectionModes`]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/orientation-detection-modes.html) parameter for the [`SST_LOCALIZE_TEXT_LINES`]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/stage-localize-text-lines.html) stage with two supported modes: `ODM_SPATIAL_REFERENCES` and `ODM_CHARS_ORIENTATION_NEURAL_NETWORK`.

- Added `TextLineOrientationCls.data` model file for text line orientation classification.

### Changed

- Default [`PDFReadingMode`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html) in [`PDFReadingParameter`]({{ site.dcvb_python_api }}core/basic-classes/pdf-reading-parameter.html) constructor changed from [`PDFRM_RASTER`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html) to [`PDFRM_MULTIMODAL`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html).

- [`MaxParallelTasks`]({{ site.dcvb_parameters_reference }}capture-vision-template/max-parallel-tasks.html) now controls the total number of concurrent Work threads in the CVR thread pool. For DBR tasks, each Localization Work and Decoding Work occupies one thread slot. DLR and DDN tasks continue to occupy one thread per task.

- [`set_device_friendly_name()`]({{ site.dcvb_python_api }}license/license-manager.html#set_device_friendly_name) now enforces parameter constraints: maximum 64 characters, allowed characters are letters (a-z, A-Z), digits (0-9), hyphen (-), underscore (_), and period (.), and must start and end with a letter or digit. Returns [`EC_PARAMETER_VALUE_INVALID`]({{ site.dcvb_python_api }}core/enum-error-code.html) if constraints are not met.

- The Linux ARM64 minimum requirement is now glibc 2.27 (Ubuntu 18.04+, Debian 10+, and CentOS/RHEL 8+).

### Improved

- Updated `MRZLocalization.data` model for improved portrait zone detection accuracy.

- [`find_portrait_zone()`]({{ site.dcvb_python_api }}id-utility/identity-processor.html#find_portrait_zone) now returns the portrait zone quadrilateral with the top-left corner of the upright portrait as the first point.

- Improved `idNumberType` field extraction accuracy for `SOUTH_AFRICA_DL` parsing.

### Fixed

- Fixed a crash that could occur in AWS Lambda environments under certain conditions.

- Fixed an issue in GS1-Databar AI `17` (YYMMDD) results where the month field could be missing a leading zero.

### Deprecations

- Marked `PDFRM_VECTOR` as deprecated (covered by [`PDFRM_MULTIMODAL`]({{ site.dcvb_python_api }}core/enum-pdf-reading-mode.html)).

## 3.4.3000 (06/30/2026)

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.

## 3.4.2001 (04/17/2026)

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.

## 3.4.2000 (03/18/2026)

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.

### Bug Fixes

- Fixed an issue where the SDK might attempt to load corrupted model resource files in rare cases.

## 3.4.1000 (02/05/2026)

### Highlights

#### AI-Powered Barcode Detection and Decoding

- **PDF417 Localization Model** – Introduces the [`PDF417Localization`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/localization-modes.html#modelnamearray) neural network model for improved detection of PDF417 barcodes, especially under challenging conditions.

- **Code39/ITF Decoding Model** – Adds the [`Code39ITFDecoder`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#modelnamearray) model for enhanced decoding of Code 39 and ITF barcodes under blurred or low-resolution conditions.

- **Deblur Models for 2D Barcodes** – Adds the [`DataMatrixQRCodeDeblur`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#modelnamearray) and [`PDF417Deblur`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#modelnamearray) models to provide more effective recovery from motion and focus blur for DataMatrix, QR Code, and PDF417 barcodes.

#### ECI (Extended Channel Interpretation) Support

- **ECI Information Return** – Adds support for retrieving Extended Channel Interpretation (ECI) data from barcodes. The new [`ECISegment`]({{ site.dbr_python_api }}eci-segment.html) class, along with the `get_eci_segments()` method in the [`BarcodeResultItem`]({{ site.dbr_python_api }}barcode-result-item.html#get_eci_segments) and [`DecodedBarcodeElement`]({{ site.dbr_python_api }}decoded-barcode-element.html#get_eci_segments) classes, enables access to character encoding information embedded in barcodes.

- **ECI-Based Text Interpretation** – Adds support for interpreting ECI segments during barcode decoding, improving compatibility with international character sets.

#### Performance Improvements

- **On-Demand Model Loading** – Implements lazy loading for AI models, reducing initialization time by loading models only when first needed.

- **Smart Model Selection** – Models are now loaded based on configured barcode formats, minimizing memory usage by excluding unused models.

- **Improved Confidence Scoring** – Enhances confidence score calculation for results from neural network models, providing more accurate quality indicators.

- **DPM Barcode Optimization** – Improves recognition rate for Direct Part Marking (DPM) barcodes commonly used in industrial and manufacturing environments.

#### Identity Document Processing

- **Enhanced Passport Processing** – Improves document edge detection accuracy for passport documents through optimized processing workflows.

- **Portrait Zone Detection** – The `MRZLocalization` model now supports detecting portrait zone on identity documents, enabling automatic extraction of photo regions.

- **New DynamsoftIdentityUtility Module** – Introduces a dedicated module for identity document processing, including the [`IdentityProcessor`]({{ site.dcvb_python_api }}id-utility/identity-processor.html) class with [`find_portrait_zone()`]({{ site.dcvb_python_api }}id-utility/identity-processor.html#find_portrait_zone) method for precise portrait positioning from passports and ID cards.

### New

- Added support for Python 3.14.

- Added [`BarcodeZoneWidthToHeightRatioRangeArray`]({{ site.dcvb_parameters_reference }}barcode-format-specification/barcode-zone-width-to-height-ratio-range-array.html) parameter for filtering barcodes based on aspect ratio constraints.

- Added [`set_result_cross_verification_criteria()`]({{ site.dcvb_python_api }}utility/multi-frame-result-cross-filter.html#set_result_cross_verification_criteria) and [`get_result_cross_verification_criteria()`]({{ site.dcvb_python_api }}utility/multi-frame-result-cross-filter.html#get_result_cross_verification_criteria) methods to `MultiFrameResultCrossFilter` for configurable multi-frame result verification.

- Added [`AuxiliaryRegionElement`]({{ site.dcvb_python_api }}core/intermediate-results/auxiliary-region-element.html) class for representing additional region information detected during processing (e.g., MRZ (Machine Readable Zone), portrait zones).

- Added `ROET_AUXILIARY_REGION` to [`EnumRegionObjectElementType`]({{ site.dcvb_python_api }}core/enum-region-object-element-type.html) enumeration for the new `AuxiliaryRegionElement` class.

- Added auxiliary region element management methods to `LocalizedTextLinesUnit`: [`get_auxiliary_region_elements_count()`]({{ site.dlr_python_api }}localized-text-lines-unit.html#get_auxiliary_region_elements_count), [`get_auxiliary_region_element()`]({{ site.dlr_python_api }}localized-text-lines-unit.html#get_auxiliary_region_element), [`set_auxiliary_region_element()`]({{ site.dlr_python_api }}localized-text-lines-unit.html#set_auxiliary_region_element), [`add_auxiliary_region_element()`]({{ site.dlr_python_api }}localized-text-lines-unit.html#add_auxiliary_region_element), [`remove_auxiliary_region_element()`]({{ site.dlr_python_api }}localized-text-lines-unit.html#remove_auxiliary_region_element), and [`remove_all_auxiliary_region_elements()`]({{ site.dlr_python_api }}localized-text-lines-unit.html#remove_all_auxiliary_region_elements).

- Added new error code [`EC_PORTRAIT_ZONE_NOT_FOUND`]({{ site.dcvb_python_api }}core/enum-error-code.html) for identity document processing.

### Changed

- `capture_multi_pages` now returns results sorted by page number.

- Barcode text encoding fallback changed from UTF-8 to ISO-8859-1 when no ECI information is present in the barcode.

- Updated default value of `compensation` parameter in [`ImageProcessor.convert_to_binary_local()`]({{ site.dcvb_python_api }}utility/image-processor.html#convert_to_binary_local) from 0 to 10.

- [`convert_to_binary_global()`]({{ site.dcvb_python_api }}utility/image-processor.html#convert_to_binary_global) and [`convert_to_binary_local()`]({{ site.dcvb_python_api }}utility/image-processor.html#convert_to_binary_local) of `ImageProcessor` class now support color, binary and grayscale images as input.

- Parser resource files (.json) have been consolidated into encrypted .data files for improved security and simplified distribution:
  - `AADHAAR.data`, `AAMVA_DL_ID.data`, `GS1_AI.data`, `MRTD.data`, `SOUTH_AFRICA_DL.data`, `VIN.data`

### Improved

- Improved license binding stability on macOS devices.

### Removed

- Removed `DataMatrixModuleIsotropic` parameter – use [`BarcodeZoneWidthToHeightRatioRangeArray`]({{ site.dcvb_parameters_reference }}barcode-format-specification/barcode-zone-width-to-height-ratio-range-array.html) instead.

- Removed `MinRatioOfBarcodeZoneWidthToHeight` parameter – use [`BarcodeZoneWidthToHeightRatioRangeArray`]({{ site.dcvb_parameters_reference }}barcode-format-specification/barcode-zone-width-to-height-ratio-range-array.html) instead.

### Fixed

- Fixed incorrect coordinate in barcode result when using neural network models with a specified region.

- Fixed crash and hang issues that could occur in certain scenarios.

- Fixed various minor bugs and improved overall stability.

## 3.2.5000 (12/16/2025)

This release includes security maintenance updates to ensure continued protection of the product.

### Security Updates

- Updated third-party libraries to incorporate the latest security fixes.

### Bug Fixes

- Fixed memory leak, crash, and hang issues in various scenarios.
- Improved stability in multi-threading operations.

## 3.2.1000 (10/14/2025)

### 🎉Milestone Release
Version 3.2.1000 introduces a series of AI-driven improvements designed to enhance barcode and MRZ detection accuracy, processing speed, and configuration flexibility.

This release focuses on practical performance gains for production environments across retail, logistics, manufacturing, and identity verification workflows.

### ✨ Key Highlights
#### AI-Powered Barcode Detection and Decoding

- New Localization Models – Introduces [`OneDLocalization`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/localization-modes.html#modelnamearray) and [`DataMatrixQRCodeLocalization`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/localization-modes.html#modelnamearray) neural network models for improved detection of **blurred / low-resolution 1D codes**, or **partially damaged DataMatrix/QR codes**.
- Specialized Decoders – Adds [`EAN13Decoder`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#modelnamearray) and [`Code128Decoder`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#modelnamearray) models optimized for **long-distance** and **motion-blurred** decoding scenarios.
- Redesigned Deblur Model – The [`OneDDeblur`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#modelnamearray) model now provides more effective recovery from **motion and focus blur**.
- Configurable Model Selection – The new `ModelNameArray` parameter supports flexible model loading and fine-grained control for specific barcode types.

#### Precision and Processing Control

- Enhanced Deblur Methods – [`DM_DEEP_ANALYSIS`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html#dm_deep_analysis) now includes sub-level control with `OneDGeneral`, `TwoDGeneral`, and `EAN13Enhanced` options.
- Barcode Count Expectation – The new [`ExpectedBarcodesCount`]({{ site.dcvb_parameters_reference }}barcode-format-specification/expected-barcodes-count.html) parameter enables **format-specific quantity control** and **early termination** in fixed-count workflows.
- Improved Region Detection – The new [`RPM_GRAY_CONSISTENCY`]({{ site.dcvb_parameters_reference }}image-parameter/region-predetection-modes.html#rpm_gray_consistency) mode provides more precise region extraction based on **grayscale uniformity** and **local consistency** for document and label processing.

#### AI-Powered MRZ Detection

- Neural MRZ Localization – The new [`MRZLocalization`]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/localization-modes.html#modelnamearray) model improves region detection accuracy and delivers up to **42.7%** faster processing for MRZ-based document workflows.
- Configurable Localization Control – The new [`LocalizationModes`]({{ site.dcvb_parameters_reference }}label-recognizer-task-settings/localization-modes.html) parameter allows configuration for text line detection.

#### Smart Document Capture

- Clarity-Based Frame Selection – Automatically selects the sharpest and highest-quality frame in live capture workflows.
- Cross-Frame Verification – Updated verification algorithms enhance result reliability.

### Performance Highlights

#### Barcode Workflows

- Up to **26.5%** higher read rates under blur conditions with as much as **44%** faster processing.
- Reliable decoding of DataMatrix and QR codes with missing or damaged finder patterns.
- Extended operational range beyond 75 cm for long-distance barcode scanning.

#### Document Workflows

- Improved performance in live video capture environments.
- Consistent document quality through clarity-based frame evaluation.
- Faster MRZ processing for high-throughput identity verification

### Developer Notes

- Backward Compatibility – Fully compatible with existing integrations; no code-level changes required for upgrade.
- Configuration Flexibility – Expanded parameter set allows comprehensive model configuration for scenario-specific tuning.
- Production Stability – All new models validated in enterprise environments.

### Changed

#### Parameter Defaults

- [`MaxThreadsInOneTask`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/max-threads-in-one-task.html): default changed from 4 → 0 (auto-detection).
- [`IncludeTrailingCheckDigit`]({{ site.dcvb_parameters_reference }}barcode-format-specification/include-trailing-check-digit.html): default changed from 1 → 0. Code128 results will no longer include the trailing check digit by default for improved compliance with standard decoding practices.

### Deprecations

- `DeblurModelNameArray` argument of [`DeblurModes`]({{ site.dcvb_parameters_reference }}barcode-reader-task-settings/deblur-modes.html) → use `ModelNameArray`.
- `append_model_buffer` method of `CaptureVisionRouter` → use [`append_dl_model_buffer`]({{ site.dcvb_python_api }}capture-vision-router/auxiliary-methods.html#appenddlmodelbuffer).

### Fixed

- Fixed an issue where accessing `Quadrilateral.points` directly would return random values instead of the expected coordinate points.

## 3.0.6000 (08/06/2025)

### Changed

- `start_capturing` now stops immediately and returns a license-related error code if none of the tasks have a valid license, instead of proceeding and returning an empty result.

### Fixed

- Fixed a bug that caused a crash when using a specific type of license.
- Fixed various minor bugs and improved overall stability.


## 3.0.4100 (07/16/2025)

### Fixed

- Fixed a bug that caused a crash when calling the `get_processed_document_result` method of `CapturedResult`.


## 3.0.4000 (07/15/2025)

### New

- **Tile-Based TIFF Image Support**: Added support for TIFF images with tile-based storage format.

- **Template Version Validation**: Introduced version checking for templates to prevent compatibility issues and mismatches.

### Improved

- **White-on-White Document Recognition**: Optimized accuracy for document detection in scenarios where white paper is placed on a white background.

### Changed

- **License Validation Behavior**: Instead of stopping execution immediately on an invalid license module, the library now continues processing and returns results from modules with valid licenses. An error is still reported to indicate the license issue.

- **PDFR License Control Removal**: Removed the license check for the PDFR module.

### Fixed

- Fixed an issue where the `get_detected_quad_result_items` method of `ProcessedDocumentResult` returned items of the wrong type.
- Fixed various minor bugs and improved overall stability.

## 3.0.3000 (05/15/2025)

### New

- Added support for appending pages to PDF files generated by `ImageIO.save_to_file`. Appending to other PDF files is not supported.
- Added new property [codewords]({{ site.dbr_python_api }}pdf417-details.html#codewords) to the `PDF417Details` class.

### Fixed

- Resolved a performance issue that could cause unusually high CPU and memory usage in some cases.

### Changed

- Removed the licensing requirement for saving PDFs.


## 3.0.2000 (04/09/2025)

### [Highlights](https://www.dynamsoft.com/release-highlights/?product=dcv3.0)

- Workflow Improvements
  - Restructured the parameter control hierarchy at all levels for finer scope definition and more granular process management, with the stage level newly added.
  - Enabled custom combinations and sequences of sections, increasing flexibility and operational customization under specific conditions.
  - Redesigned document normalization sections to better accommodate diverse document processing operations.
  
- Deep Learning Integration
  - Improved the reading rate of 1D barcode by introducing a new deblurring deep-learning model.
  - Enhanced text recognition capabilities with deep learning-based text-line recognition.

- Algorithm Enhancements
  - Enabled deduplication at the Region of Interest (ROI) level to consolidate results from multiple tasks.
  - Enhanced the text recognition workflow by integrating improved multi-step recognition processes and validation methods.
  - Improved the CODE_128 and DataMatrix DeepAnalysis algorithms for better decoding accuracy and performance.
  - Added support for new barcode types: CODE_32, MATRIX_25, KIX, and TELEPEN.
  - Added GS1 Application Identifiers (AI) support for improved code parsing capabilities.

- Engineering Optimizations
  - Unified template-loading logic to reduce I/O overhead.
  - Added support for capturing data from multi-page files, including PDF and TIFF formats.
  - Implemented conversion functionality between `ImageData` and image files, including both on-disk and in-memory files.

### Changed

#### Document Result Names

The document results and the `ImageManager` class have new names in v3.x. Replace the v2.x names in your code as follows:

| v2.x | v3.x |
|------|------|
| `get_detected_quads_result()` and `get_normalized_images_result()` of `CapturedResult` | [`get_processed_document_result()`]({{ site.dcvb_python_api }}capture-vision-router/auxiliary-classes/captured-result.html#get_processed_document_result) |
| `DetectedQuadsResult` and `NormalizedImagesResult` | [`ProcessedDocumentResult`]({{ site.ddn_python_api }}processed-document-result.html) |
| `get_items()` of `DetectedQuadsResult` | [`get_detected_quad_result_items()`]({{ site.ddn_python_api }}processed-document-result.html#get_detected_quad_result_items) |
| `get_items()` of `NormalizedImagesResult` | [`get_deskewed_image_result_items()`]({{ site.ddn_python_api }}processed-document-result.html#get_deskewed_image_result_items) or [`get_enhanced_image_result_items()`]({{ site.ddn_python_api }}processed-document-result.html#get_enhanced_image_result_items) |
| `NormalizedImageResultItem` | [`DeskewedImageResultItem`]({{ site.ddn_python_api }}deskewed-image-result-item.html) or [`EnhancedImageResultItem`]({{ site.ddn_python_api }}enhanced-image-result-item.html) |
| `get_location()` of `NormalizedImageResultItem` | [`get_source_deskew_quad()`]({{ site.ddn_python_api }}deskewed-image-result-item.html#get_source_deskew_quad) of `DeskewedImageResultItem` |
| `on_detected_quads_received()` and `on_normalized_images_received()` of `CapturedResultReceiver` and `CapturedResultFilter` | [`on_processed_document_result_received()`]({{ site.dcvb_python_api }}capture-vision-router/auxiliary-classes/captured-result-receiver.html#on_processed_document_result_received) |
| `CRIT_NORMALIZED_IMAGE` | [`CRIT_DESKEWED_IMAGE` or `CRIT_ENHANCED_IMAGE`]({{ site.dcvb_python_api }}core/enum-captured-result-item-type.html) |
| `save_to_file()` of `ImageManager` | [`save_to_file()`]({{ site.dcvb_python_api }}utility/image-io.html#save_to_file) of `ImageIO` |
| `draw_on_image()` of `ImageManager` | [`draw_on_image()`]({{ site.dcvb_python_api }}utility/image-drawer.html#draw_on_image) of `ImageDrawer` |
