# The Need for Medically Aware Video Compression in Gastroenterology

## Abstract

Compression is essential to storing and transmitting medical videos, but the effect of compression on downstream medical tasks is often ignored. Furthermore, systems in practice rely on standard video codecs, which naively allocate bits between medically relevant frames or parts of frames. In this work, we present an empirical study of some deficiencies of classical codecs on gastroenterology videos, and motivate our ongoing work to train a learned compression model for colonoscopy videos. We show that two of the most common classical codecs, H264 and HEVC, compress medically relevant frames statistically significantly worse than medically nonrelevant ones, and that polyp detector performance degrades rapidly as compression increases. We explain how a learned compressor could allocate bits to important regions and allow detection performance to degrade more gracefully. Many of our proposed techniques generalize to medical video domains beyond gastroenterology.

## 1 Introduction

Colorectal cancer is the third most common cancer diagnosed in the US and worldwide. Colonoscopies, a video-based diagnostic procedure, are one of the most common screening tools. Over 15 million colonoscopies are performed in the US each year, leading to an enormous amount of video transmission and storage for tasks like medical records, physician education, report generation, and training medical models. Data-driven machine learning models that perform polyp detection and coverage detection need these videos to train and evaluate.

H264 and High Efficiency Video Coding (HEVC) are two of the most common classical (non-machine learning based) video codecs. The quality versus size tradeoff is controlled using the "Quantization Parameter" (QP), which ranges from 0 (lossless) to 51 (most compressed). QP and other parameters can be tuned to match target quality requirements, but the transform-based compression algorithms are unable to take advantage of video domain specific properties, such as the texture and camera motion that are specific to colonoscopies.

Previous attempts to achieve diagnostically-lossless compression, or to reduce the degradation of medically relevant regions of interest, include modifying classical codecs to take advantage of medical properties, leveraging superresolution, and applying different quality compression algorithms on specifically identified regions of interest. Researchers have also explored tuning classical codecs to specific medical domains, such as ultrasound. However, fully data-driven, modern image and video compression algorithms have yet to be applied to the medical domain.

Nick Johnston∗ Google Research nickj@google.com

[figures/fig_001.png]

Figure 1: Left) 25th, 50th, and 75th percentile compression rates across 80 colonoscopy videos for difference QP values of H264 and HEVC. Middle) Frame compression frame quality, as measured by PSNR-CbCr. See Appendix for other metrics. Right) Polyp detector performance as a function of compression factor.

## 2 Experiments

Data: As our colonoscopy video dataset was collected from screening colonoscopy procedures performed in three hospitals. We used a detector trained on a 16K video subset of the dataset, and we computed our classical codec analyses on a different 80 video subset (2.2M frames, 15K polyp frames). All videos and metadata were deidentified according to the Health Insurance Portability and Accountability Act Safe Harbor. Ground truth polyp labeling was provided by the gastroenterologist annotators described in. The annotators were paid on an hourly basis, and pay was not based on the results they provided. The videos were compressed using H264 QP20 when transmitted from the hospitals. To justify our analyzing already-compressed videos, we used a small number of lossless videos to investigate the impact of re-compressing compressed videos to QPN (so called "generation loss"). We found that the impact was negligible (see Appendix for details).

Compression metrics: We evaluate frame quality using two standard image metrics: PSNR-CbCr and PSNR-Y. PSNR is the standard "Peak Signal to Noise Ratio" derived from the mean squared error between pixels in the original frame and the compressed frame. The value of the pixels depends on the type of PSNR computation:"CbCr" corresponds to PSNR between chroma of the frames, and "Y" corresponds to PSNR between luminance of the frames.

Polyp detector metrics: We evaluate polyp detector performance using the same methodology as. We report the AUC value of sensitivity versus false positive rate for various thresholds of the detector. The threshold determines how "confident" the polyp detector must be to register a detection, so the AUC curve captures the detector's performance across a range of sensitivity scores.

Polyp detector model: The polyp detector is a production-grade polyp detector, as described in. The architecture is RetinaNet with training and hyperparameters described in. The polyp detector demonstrates state-of-the-art performance on colonoscopy procedure videos as well as diagnostically challenging polyps.

## 3 Results

Compression rates: Figure 1 (left) shows the distribution of compression rates on colonoscopy videos for H264 and HEVC by QP value. At QP 51 (the highest compression rate for both classical codecs), HEVC achieved significantly more compression: the 25th, 50th, and 75th percentile compression rates were (43.6, 51.8, 56.5) for HEVC and (28.3, 39.8, 44.5) for H264.

Compression quality: Figure 1 (middle) shows the compression rate versus frame quality distribution for H264 and HEVC. Importantly, we see that H264 and HEVC compress the most medically relvant frames statistically significantly worse: treating each QP value separately, a two-sided Kolmogorov-Smirnov test between distribution of PSNR-CbCr shows that the frame quality is lower for polyp frames than for all frames. For each QP value, N1 = 2189948, $N_{2}=15457$, H264 (HEVC) maximum p-value over all tests is 1.4 ∗ 10-118 (1.4 ∗ 10-30 ), mean test statistic $0.13$ ($0.11$). For the same test with PSNR-Y, see the Appendix. Figure 2 top two rows show the lowest quality compressed frames inside the body according to PSNR-CbCr, with and without polyps (for the absolute worst quality compressed frames, see the Appendix).

Detector performance: Figure 1 (right) shows the polyp detector performance as a function of compression rate. Videos can be compressed by factors of 4.7x and 7.3x before dropping below 99% the base performance for H264 and HEVC respectively, 10.6x and 20.8x for 95%, and 14.3x and 30.4x for 90%. In addition to getting better frame quality and higher compression rates, the detector performs 0.057 AUC better and a 29% relative improvement 2 on HEVC videos compared to H264, as the same compression rate. The same holds in the "practical" regime of compression rates that achieve at least 95% the AUC of the original model: AUC is on average 0.26 AUC improved with a 23% relative improvement in AUC.

[figures/fig_002.png]

Figure 2: Qualities measured by PSNR-CbCr. Concatenated images are original frame on the left, compressed on the right. Left upper (lower)) Worst compressed frames by H264 (HEVC) QP40. Right upper (lower)) Worst compressed frames by H264 (HEVC) QP40 that have a polyp. 3rd row) A high level description of learned neural video compression (diagram from ).

## 4 Future work

Ongoing work involves addressing the deficiencies of classical codecs in preserving medically relevant information. Our primary proposed solution is to leverage data-driven or "learned" compression using the recent Video Compression Transformer model. This model shows especially useful properties, such as the ability to capture domain-specific synthetic camera motion and domain-specific texture characteristics. We also plan to explore the complex relationship between training on videos compressed using one algorithm (e.g. H264 QP20), but run on a different type of compression during inference (e.g. lossless).

There are a number of ways to inject colonoscopy-specific information into a learned compressor. First, we can simply train the compression model on colonoscopy data, and it will learn to recreate videos with colonoscopy texture and video motion. Second, we can use colonoscopy data as a validation set to pick model hyperparameters (see for an example of the potential impact of just using data to select model hyperparameters). Third, we can explore oversampling from polyp frames during training. Fourth, we can add a weight factor to the training loss on polyp frames during training. Fifth, we can add a weight factor on the training loss for polyp subregions of frames. Sixth, we can add polyp detectors directly to the compressor loss function (as well as other differentiable medical models, such as polyp type classification). Seventh, we can co-train the compression model with the detection model to maximize detector performance on the compressed videos.

## Acknowledgments and Disclosure of Funding
