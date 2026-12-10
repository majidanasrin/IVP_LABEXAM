# IVP_LABEXAM
# Image Denoising Using Non-Local Means (NLM)

## 1. Overview

This project implements and compares different image denoising techniques to remove Gaussian noise from a grayscale image. A 256 × 256 crop of a personal photograph is used as the input. Gaussian noise is added to the image, and four denoising methods are applied and evaluated.

The methods used are:
- Non-Local Means (NLM) – implemented from scratch.
- Gaussian Filtering.
- Bilateral Filtering.
- OpenCV Fast Non-Local Means.

The performance of each method is evaluated using Peak Signal-to-Noise Ratio (PSNR), Structural Similarity Index (SSIM), execution time and method-noise visualization.

## 2. Input Image and Noise Generation

The input photograph is converted into grayscale and cropped to 256 × 256 pixels.

Gaussian noise is added using:

\[
\sigma = 10 + (K \bmod 20)
\]

Where K represents the register number.

Gaussian noise follows a normal distribution:

\[
N \sim \mathcal{N}(0,\sigma^2)
\]

The noisy image is generated using:

\[
I_{noisy}=I_{original}+N
\]

Pixel values are clipped to the range [0, 255].

The original image is retained as the reference for evaluating the denoising results.

## 3. Methodology

### 3.1 Non-Local Means from Scratch

Non-Local Means removes noise by comparing similar image patches rather than considering only neighbouring pixels.

The implementation uses:
- Patch size: 7 × 7.
- Search window: 21 × 21.
- Filtering parameter: h = 0.8 × σ.

The algorithm calculates squared differences between patches, applies noise correction, calculates similarity weights using an exponential function and estimates each pixel using a weighted average.

NumPy vectorisation and OpenCV's box filtering are used to improve computational efficiency.

### 3.2 Gaussian Filtering

Gaussian filtering smooths the image using a Gaussian kernel. It reduces noise but may blur edges and fine details.

### 3.3 Bilateral Filtering

Bilateral filtering considers both spatial distance and intensity differences. It reduces noise while attempting to preserve important image edges.

### 3.4 OpenCV Fast NLM

OpenCV provides an optimized implementation of Non-Local Means through `cv2.fastNlMeansDenoising()`. It uses patch similarity to reduce noise efficiently.

## 4. Experimental Results

The following results were obtained:

| Image / Method | PSNR (dB) | SSIM | Runtime (sec) |
|---|---:|---:|---:|
| Original | ∞ | 1.0000 | – |
| Noisy | 21.0026 | 0.3187 | – |
| Gaussian | 27.8154 | 0.6989 | 0.0086 |
| Bilateral | 25.1533 | 0.5156 | 0.0180 |
| OpenCV Fast NLM | 28.5771 | **0.7902** | 0.0897 |
| Our NLM | **28.6178** | 0.7900 | 0.3318 |

### Result Analysis

- **Gaussian:** Reduced noise quickly but produced some loss of image details.
- **Bilateral:** Preserved some edges but achieved lower PSNR and SSIM than Gaussian filtering in this experiment.
- **OpenCV Fast NLM:** Achieved high PSNR and SSIM, indicating good noise reduction and structural preservation.
- **Our NLM:** Achieved the highest PSNR of 28.6178 dB, with an SSIM of 0.7900.

Gaussian filtering was the fastest method, while the manually implemented NLM required more execution time than OpenCV Fast NLM.

## 5. Method Noise Analysis

Method noise is calculated by subtracting the denoised image from the noisy image:

\[
R=I_{noisy}-I_{denoised}
\]

It helps identify whether a filtering method removes unwanted noise or also removes useful image details.

Ideally, method noise should contain mostly random noise-like patterns without recognizable image structures.

### Observations

- Gaussian filtering showed visible facial structures in the residual, indicating that some image details were removed.
- Bilateral filtering produced mostly random-looking patterns.
- OpenCV Fast NLM and our NLM showed similar residual patterns.
- Both NLM implementations demonstrated similar denoising behaviour.

Method-noise analysis should be considered along with PSNR, SSIM and the appearance of the denoised images.

## 6. Conclusion

The experiment demonstrates the implementation and comparison of four image-denoising techniques for removing Gaussian noise.

The manually implemented Non-Local Means achieved the highest PSNR, while OpenCV Fast NLM achieved the highest SSIM. Both NLM methods performed better than Gaussian and Bilateral filtering in terms of the measured reconstruction quality for the selected image and parameters.

Gaussian filtering had the lowest execution time, whereas the manually implemented NLM required more processing time due to its patch-search operations.

Overall, the experiment demonstrates the effectiveness of patch-based Non-Local Means denoising and the importance of evaluating image quality using PSNR, SSIM, runtime and method-noise analysis.

## 7. Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-image
- Google Colab

## 8. Google Colab Notebook

**Colab Link:** [Add your Google Colab notebook link here]

## 9. Output Images

Upload your generated output images into an `outputs` folder in your GitHub repository and use the following Markdown to display them.

### Original and Noisy Images

```markdown
![Original Image](outputs/original.png)
![Noisy Image](outputs/noisy.png)
```

### Denoised Images

```markdown
![Gaussian](outputs/gaussian.png)
![Bilateral](outputs/bilateral.png)
![OpenCV Fast NLM](outputs/openCV_fast_nlm.png)
![Our NLM](outputs/our_nlm.png)
```

### Method Noise Images

```markdown
![Gaussian Method Noise](outputs/gaussian_method_noise.png)
![Bilateral Method Noise](outputs/bilateral_method_noise.png)
![OpenCV NLM Method Noise](outputs/open_cv_fast_nlm_method_noise.png)
![Our NLM Method Noise](outputs/our_nlm_method_noise.png)
```
