# medical-image-registration-ablation

this is my systematic ablation study on deep learning-based medical image registration. it's a comprehensive research project examining how different architectural components and regularization techniques affect registration performance. you can check out the interactive implementation here: [google colab notebook](https://colab.research.google.com/drive/1HML9ryyl3VT6ns7VdQRk-geY5CPckM8A#scrollTo=CZDefQXaf2qi).

## why i made this project

i wanted to understand what actually drives performance improvements in medical image registration models. there's a lot of work combining different techniques (affine transformations, regularization losses, multi-stage architectures), but it wasn't clear which components were actually contributing to better results. so i designed a systematic ablation study to isolate and measure the individual effects of architectural choices versus regularization techniques on registration accuracy.

## how i built it

- **framework**: pytorch for deep learning
- **dataset**: oasis brain mri segmentation maps (394 training, 20 test subjects)
- **models**: 4 different variants to isolate component effects
- **evaluation**: comprehensive metrics including mse improvement, ncc, deformation analysis
- **environment**: google colab for reproducible research
- **version control**: github for code organization

i worked on building four distinct model variants, implementing comprehensive regularization techniques, and creating robust evaluation metrics. the colab environment made it easy to experiment with different architectures while keeping everything reproducible and shareable.

## struggles & learnings

- **data preprocessing challenges**: working with 3d medical imaging data required careful handling of memory constraints and batch processing. i learned how to efficiently load and process 128x128x128 volume pairs.
- **regularization tuning**: finding the right balance between different loss components was tricky. too much regularization made deformations too rigid, too little led to unrealistic transformations. i had to experiment with different weight combinations.
- **evaluation complexity**: medical image registration evaluation goes beyond simple accuracy metrics. i learned to implement and interpret specialized metrics like jacobian determinants, normalized cross-correlation, and anatomical plausibility measures.
- **computational constraints**: training 3d models is memory-intensive. i learned optimization techniques like gradient clipping, memory-efficient data loading, and how to leverage colab's gpu resources effectively.
- **ablation study design**: designing a fair comparison between different architectural choices required careful consideration of hyperparameters, training procedures, and evaluation protocols.

## key findings

our systematic analysis revealed some surprising results:

- **regularization losses are the primary performance driver** - achieving 21.3% relative mse improvement
- **affine components provide modest additional benefits** - but the computational cost may not always be justified
- **combined approaches achieve optimal performance** - 25.8% relative mse improvement when properly balanced
- **computational efficiency maintained** - enhanced regularization provides accuracy gains with negligible computational overhead

## what's next

i'd like to extend this work in several directions:

- exploring transformer-based architectures for registration
- investigating the effects on different anatomical regions
- developing adaptive regularization techniques that adjust based on local image characteristics
- applying these findings to other medical imaging modalities (ct, mri different sequences)
- creating more efficient training procedures based on the ablation insights

[![Athena Award Badge](https://img.shields.io/endpoint?url=https%3A%2F%2Faward.athena.hackclub.com%2Fapi%2Fbadge)](https://award.athena.hackclub.com?utm_source=readme)

