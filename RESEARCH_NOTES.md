# Research Notes

## Successful Findings

- All four models were successfully trained and evaluated.
- CNN Variation 1 achieved the highest test accuracy of 91.71% and macro-F1 of 91.69%.
- A shallower CNN achieved better classification performance than the deeper CNN configurations tested.

## Unsuccessful Findings

- Increasing the number of convolutional layers did not consistently improve model performance.
- The CNN models showed indications of overfitting during training.
- Misclassification frequently occurred between visually similar categories, especially Shirt and T-shirt/top.

## Research Limitations

1. The experiment used only the Fashion-MNIST dataset.
2. Images were limited to 28 × 28 grayscale resolution.
3. Only one random seed was used.
4. Hyperparameters were fixed without systematic optimization.
5. Generalization to real-world fashion images was not evaluated.

## Future Research Opportunities

1. Investigate the effect of dropout, data augmentation, and early stopping on CNN overfitting.
2. Develop a lightweight CNN architecture that balances classification performance and computational efficiency.
3. Evaluate model generalization using higher-resolution, real-world fashion product images.

## Conclusion

Within the experimental configuration, increasing CNN depth did not necessarily improve classification performance. Variation 1 provided the highest macro-F1 with fewer parameters and shorter training time than the deeper CNN models.
