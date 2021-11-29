Welcome to the JEM_CRS wiki!
## Stats. Paper

### Experiments
1. Simplified no-aug, x-ent. x-ent_no_aug.txt. rise2
2. Simplified no-aug energy. max-ent_no_aug.txt, max_entropy
3. Simplified aug, x-ent. x-ent_aug.txt, with_aug
4. Simplified aug, energy. max-ent_aug.txt, energy_with_aug
5. Full aug, x-ent. ?, full_with-aug_x-ent
6. Full aug, max-ent, full_with-aug_max-ent25_23.txt, full_with-aug_max-ent, 27 epoch (now 43)
7. Simplified full aug, abs energy, loss_acc_abs_energy.txt, energy_with_aug_abs

### Adversarial attacks
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/adversarials.png)

Baseline is ```with_aug```, JEM is ```full_with-aug_max-ent```, JEM-CRS is ```energy_with_aug```, JEM-CRS-abs is ```energy_with_aug_abs```.

### Individual experiments
#### with_aug
##### Info
Simplified aug, x-ent. 
Loss/accuracy file: x-ent_aug.txt

##### Calibration
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/calibration_with_aug_train_b.png)

##### OOD
px 0.9627, py 0.9248, pxg 0.0548

##### Histogram
SVHN (10622.421583874988, 3215.20632438599), CFAR10 (9619.654010811386, 2322.3337592510443)
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/Hist_energy_CFAR10_SVHN_with-aug_x-ent.png)

#### energy_with_aug
##### Info
Simplified aug, energy. 
Loss/accuracy file: max-ent_aug.txt

##### Calibration
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/calibration_energy_NG_with_aug_train_b.png)

##### OOD
px 0.5906, py 0.8834, pxg 0.8142

pxgrad with CFAR10, -0.18

##### Histogram
SVHN (0.6146390335987447, 0.34793206682796207), CFAR10 (0.5247672311536231, 0.2903496373453785)
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/Hist_energy_CFAR10_SVHN_energy_with_aug.png)

#### full_with-aug_x-ent
##### Info
Full aug, x-ent.

##### Calibration
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/calibration_full_with-aug_x-ent_train.png)

##### OOD
px 0.9794, py 0.9438, pxg 0.0268

pxgrad with CFAR10, -45.0

##### Histogram
SVHN (4863.990325598328, 1565.8818676083329), CFAR10 (5962.966839830684, 2480.190681845058)
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/Hist_energy_CFAR10_SVHN_full_with-aug_x-ent.png)

#### full_with-aug_max-ent
##### Info
Full aug, max-ent. 27 epoch
Loss/accuracy file: full_with-aug_max-ent25_23.txt

##### Calibration
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/calibration_energy_G_with_aug_48Ep_train.png)

##### OOD
px 0.5077, py 0.8919, pxg 0.6997

pxgrad with CFAR10, -0.28

##### Histogram
SVHN (1.3675606831479843, 0.6554556354826173), CFAR10 (1.2560501007279703, 0.6918644111510235)
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/Hist_energy_CFAR10_SVHN_full_with-aug_max-ent.png)

#### energy_with_aug_abs
##### Info
Simplified full aug, abs energy, 
Loss/accuracy file: loss_acc_abs_energy.txt

##### Calibration
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/calibration_energy_with_aug_abs.png)

##### OOD
px 0.6812, py 0.9020, pxg 0.8320

pxgrad with CFAR10, -0.05

##### Histogram
SVHN (0.618429350996294, 0.015465879793955738), CFAR10 (0.6144466695374307, 0.00980336144007977)
![JEM](https://github.com/Crane-Stat-Analysis-Measurement-of-NN/JEM/blob/master/experiment_output/images/Hist_energy_CFAR10_SVHN_energy_with_aug_abs.csv.png)
