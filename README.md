# Low-Light-Images
Denoising and 4x Super-Resolution of Low-Light Images


Overview
The goal of this competition is to develop robust deep learning models capable of denoising and enhancing the resolution of low-light images. Participants will work with a dataset of low-light images affected by noise and poor visibility, aiming to produce high-quality outputs that are both visually appealing and rich in detail. Specifically, the task is to denoise the images and perform 4x super-resolution, significantly improving their clarity and resolution.




Description:
Traditional camera sensors struggle in low-light environments, resulting in images that are not only dark but also plagued by heavy noise and low spatial resolution. In this challenge, you will develop robust deep learning models capable of jointly denoising and enhancing the resolution of such images.

Using the RELLISUR dataset, you are provided with real-world low-light pairs. Your task is to perform 4x Super-Resolution (SR), transforming low-resolution, noisy inputs into high-resolution, clean outputs.

The Challenge Most enhancement algorithms fail because noise in low-light images is non-Gaussian (heteroscedastic) and becomes amplified during upscaling. You must design a pipeline that can:

Denoise: Remove sensor noise without blurring structural details.
Illuminate: Restore natural brightness and color balance.
Upscale: Perform 4x super-resolution to recover high-frequency textures.



Evaluation:
Submissions will be assessed based on RMSE score.
