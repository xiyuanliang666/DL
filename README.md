# DL

# AI6103-ResNet18-Hyperparameter-Experiments
The file ResNet.ipynb contains the experimental implementation and research results for the AI6103 homework assignment, focusing on **the impact of hyperparameters and batch normalization modification on ResNet-18 performance** on the CIFAR-10 dataset. 

## Core Work
1. Conducted experiments on three initial learning rates (0.1, 0.01, 0.001) without weight decay and learning rate schedules, training for 15 epochs to test their impact on model convergence.
2. Compared two learning rate schedules (cosine annealing, constant) using the optimal initial learning rate, training for 300 epochs to evaluate convergence stability and generalization.
3. Tested two weight decay coefficients ($5×10^{-4}$, $1×10^{-2}$) with the optimal learning rate and cosine annealing schedule to explore regularization effects.
4. Implemented a customized batch normalization (BN) layer (detaching channel-wise mean and standard deviation from gradient computation) and compared it with standard BN under the optimal hyperparameter configuration.
5. Selected the best model based on validation set performance and evaluated it on the held-out CIFAR-10 test set.

## Key Results
1. The optimal initial learning rate was 0.01, achieving a train accuracy of 91.13% and val accuracy of 86.32%, outperforming 0.1 and 0.001.
2. Cosine annealing schedule outperformed the constant schedule in the final stage: final val accuracy reached 92.84% (vs. 92.07% for constant) with lower and more stable validation loss.
3. A larger weight decay coefficient ($1×10^{-2}$) yielded better generalization, with the best val loss of 0.1784 and val accuracy of 95.27%, surpassing the smaller coefficient ($5×10^{-4}$).
4. Customized BN caused severe performance degradation, with best val accuracy only 25.06%, far lower than the 95.27% of standard BN.
5. The optimal model configuration achieved a test loss of 0.1937 and test accuracy of 94.78% on the CIFAR-10 test set.

## Analysis & Findings
1. **Learning Rate Impact**: The learning rate of 0.01 balances update step size and stability, avoiding overshooting (from 0.1) and slow convergence (from 0.001). Early validation loss is lower than training loss due to data augmentation, while later overfitting leads to higher validation loss.
2.  **Learning Rate Schedule Advantage**: Cosine annealing enables smooth learning rate decay, suppressing late-stage loss oscillations in the constant schedule, and achieves better generalization by refining parameter updates near the optimal solution.
3.  **Weight Decay Mechanism**: Larger weight decay coefficients constrain model complexity, mitigating overfitting and improving generalization; smaller coefficients result in insufficient regularization, leading the model to overfit training noise.
4.  **Batch Normalization Importance**: Standard BN propagates gradients through batch statistics, smoothing the loss landscape and stabilizing optimization. Customized BN loses batch-level statistical guidance, causing noisy gradients, inefficient convergence, and near-random classification performance.
5.  **Optimal Configuration Insight**: The combination of appropriate initial learning rate, smooth learning rate scheduling, and strong weight decay maximizes ResNet-18's performance on CIFAR-10, while the core mechanism of standard BN is irreplaceable for stable training.
