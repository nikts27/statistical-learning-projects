# Εργασία Β: Kernel PCA και LDA σε CIFAR-10 και EA SPORTS FC 27

[Αρχική σελίδα](../README.md) · [Έκθεση (PDF)](report/KPCA_LDA_Report.pdf) · [Εργασία Α (SVM)](../part_A_SVM/README.md)

Υποχρεωτική εργασία (Μέρος Β) στο μάθημα «Υπολογιστική Νοημοσύνη – Στατιστική Μάθηση», Α.Π.Θ., 2026.

## Σκοπός και ερευνητικά ερωτήματα

Στην Εργασία Α ο μη γραμμικός πυρήνας βοήθησε πολύ το SVM στο CIFAR-10 και καθόλου στο FC 27, ενώ η PCA κόστισε 5–7 μονάδες στο FC 27. Εδώ ρωτάμε:

> **Ήταν το όφελος του πυρήνα και η αποτυχία της PCA ιδιότητες των δεδομένων ή του SVM;**

Κρατάμε τα ίδια δεδομένα, splits και πυρήνες, και αλλάζουμε τον αλγόριθμο μάθησης: KPCA (μη γραμμικά χαρακτηριστικά, χωρίς ετικέτες) → LDA (εποπτευόμενη προβολή σε 9 ή 11 διαστάσεις) → NCC ή k-NN.

| | Ερευνητικό ερώτημα |
|---|---|
| RQ8 | Επαναλαμβάνεται το μοτίβο «ο πυρήνας βοηθά στο CIFAR-10, όχι στο FC 27» με διαφορετικό αλγόριθμο μάθησης; |
| RQ9 | Ανακτά η εποπτευόμενη προβολή (LDA) την πληροφορία που χάνει η μη εποπτευόμενη (PCA/KPCA); Πόσες συνιστώσες χρειάζονται; |
| RQ10 | Γίνονται ο NCC και ο k-NN ανταγωνιστικοί με τα SVM στον χώρο της KPCA+LDA; |
| RQ11 | Ποιος είναι ο συμβιβασμός ακρίβειας και κόστους, και πόσα δείγματα χρειάζεται η KPCA; |
| RQ12 | Δίνει η δική μας υλοποίηση της KPCA και της LDA τα ίδια αποτελέσματα με τη scikit-learn; |

## Βασικά αποτελέσματα (test set)

| Μοντέλο | CIFAR-10 | FC 27 |
|---|---|---|
| Καλύτερο SVM της Εργασίας Α | **57,0%** (RBF) | **76,3%** (γραμμικό, πολυωνυμικό) |
| Γραμμική KPCA+LDA, 51-NN | 44,3% | 74,1% |
| Πολυωνυμική KPCA+LDA, 51-NN | 54,8% | 75,6% |
| RBF KPCA+LDA, NCC | 55,4% | 74,3% |
| RBF KPCA+LDA, 51-NN (κύριο μοντέλο) | 55,9% | 75,3% |
| RBF KPCA+LDA, RBF SVM στον ίδιο χώρο | 56,1% | 76,1% |

![Ακρίβεια ανά πυρήνα και αλγόριθμο μάθησης](results/figures/partB_kernels.png)

- **Ο πυρήνας:** με NCC και k-NN, ο RBF κερδίζει ~12–14 μονάδες έναντι του γραμμικού στο CIFAR-10 και ~1–3 στο FC 27.
- **Η σύγκριση με το SVM:** η KPCA+LDA δεν ξεπερνά το καλύτερο SVM σε κανένα dataset. Στο FC 27, με SVM στον ίδιο χώρο, η διαφορά παύει να είναι ανιχνεύσιμη.
- **Το κόστος:** στο CIFAR-10, με KPCA σε 10.000 εικόνες, η εκπαίδευση διαρκεί ~10 λεπτά έναντι ~1,5 ώρας των SVM, με ~2,7 μονάδες χαμηλότερη ακρίβεια από το RBF SVM.

Η πλήρης ανάλυση, οι έλεγχοι McNemar και οι περιορισμοί βρίσκονται στην [έκθεση](report/KPCA_LDA_Report.pdf).

## Οδηγός ανάγνωσης των notebooks

| # | Notebook | Τι εξετάζει | RQ | Διάρκεια στο Kaggle |
|---|---|---|---|---|
| 08 | [`08_kpca_lda_implementation`](notebooks/08_kpca_lda_implementation.ipynb) | Δική μας KPCA, LDA και NCC, επαλήθευση έναντι της scikit-learn, κόστος, φάσμα ιδιοτιμών | 9, 11, 12 | ~25 λεπτά |
| 09 | [`09_kpca_lda_cifar10_selection`](notebooks/09_kpca_lda_cifar10_selection.ipynb) | CIFAR-10: επιλογή πυρήνα, $m$, $\beta$ και ταξινομητή στο validation set | 8, 9, 10, 11 | ~1 ώρα 15 λεπτά |
| 10a | [`10a_kpca_lda_cifar10_final_rbf`](notebooks/10a_kpca_lda_cifar10_final_rbf.ipynb) | CIFAR-10: KPCA με Lanczos και στις 50.000 εικόνες, τελικά μοντέλα RBF | 8, 9, 10, 11 | ~3 ώρες |
| 10b | [`10b_kpca_lda_cifar10_final_poly_linear`](notebooks/10b_kpca_lda_cifar10_final_poly_linear.ipynb) | Το ίδιο για τον πολυωνυμικό και τον γραμμικό πυρήνα | 8, 9, 10, 11 | ~2 ώρες 35 λεπτά |
| 10c | [`10c_svm_in_lda_space_cifar10`](notebooks/10c_svm_in_lda_space_cifar10.ipynb) | CIFAR-10: SVM στον χώρο της KPCA+LDA | 10 | ~3 ώρες |
| 11 | [`11_kpca_lda_fc27`](notebooks/11_kpca_lda_fc27.ipynb) | FC 27: επιλογή με 5-fold CV, τελικά μοντέλα, σφάλματα, πλήθος δειγμάτων αναφοράς | 8, 9, 10, 11 | ~2 ώρες 30 λεπτά |
| 11b | [`11b_svm_in_lda_space_fc27`](notebooks/11b_svm_in_lda_space_fc27.ipynb) | FC 27: SVM στον χώρο της KPCA+LDA | 10 | ~50 λεπτά |
| 12 | [`12_partB_synthesis`](notebooks/12_partB_synthesis.ipynb) | Σύνθεση: τελικοί πίνακες, McNemar με Holm, σχήματα | 8, 10, 11 | <1 λεπτό |

## Επανεκτέλεση

Τα notebooks διαβάζουν μόνο τα δεδομένα και δεν εξαρτώνται από αρχεία άλλων notebooks, εκτός από το 12.

- **08, 09, 10a, 10b, 10c:** CIFAR-10 (python version). Στο Kaggle τα αρχικά batches ανέβηκαν ως ιδιωτικό dataset `cifar10-svm-data`.
- **11, 11b:** το dataset [EA SPORTS FC 27 Player Ratings](https://www.kaggle.com/datasets/mikedpad/ea-sports-fc27-player-ratings) (στιγμιότυπο 12/09/2026).
- **12:** μόνο το [`partB_test_predictions.csv`](results/tables/partB_test_predictions.csv). Στο Kaggle το ανεβάζουμε ως μικρό dataset. Τρέχει και τοπικά από τον φάκελο `notebooks/`, αν υπάρχει ο φάκελος εξόδου `/kaggle/working`.

**Περιβάλλον:** Kaggle Notebooks, CPU, 4 πυρήνες, 31 GB RAM, Python 3.13.18, NumPy 2.1.3, SciPy 1.16.3, scikit-learn 1.6.1 ([`requirements.txt`](../requirements.txt)). Τα splits είναι ίδια με της Εργασίας Α (seed 42) και η ταύτισή τους ελέγχεται με SHA-256. Όλες οι επιλογές έγιναν σε validation set ή cross-validation, και η προεπεξεργασία, η KPCA και η LDA εκτιμώνται μόνο από δεδομένα εκπαίδευσης.

## Προσωπική συνεισφορά

| Τύπος | Συνεισφορά | Πού |
|---|---|---|
| Δική μας υλοποίηση | KPCA, LDA και NCC σε NumPy (`OurKernelPCA`, `OurLDA`, `OurNearestCentroid`) | 08 §2 |
| Δική μας υλοποίηση | Γρήγορη LDA για πολλά $m$ (`NestedLDA`) και ψηφοφορία k-NN για πολλά $k$ (`knn_vote`) | 09 §2 |
| Δική μας υλοποίηση | KPCA σε 50.000 εικόνες με Lanczos κατά μπλοκ (`OurKernelPCALanczos`) και PCA από τη συνδιακύμανση (`OurPCA`) | 10a §2, 10b §2 |
| Δική μας υλοποίηση | Ακριβές τεστ McNemar και διόρθωση Holm (`mcnemar_exact`, `holm`) | 11, 12 |
| Δική μας πειραματική ανάλυση | Επιλογή πυρήνα, $m$, $\beta$ και $k$, αξία της LDA, πλήθος δειγμάτων αναφοράς, ακρίβεια έναντι κόστους, διαχωρισμός του ρόλου του χώρου και του ταξινομητή | 09–12 |
| Έτοιμη υλοποίηση βιβλιοθήκης | Ιδιοανάλυση, Cholesky, SVD, QR (SciPy/NumPy), `SVC`, αναζήτηση γειτόνων, `StandardScaler`, folds και μετρικές (scikit-learn) | – |

## Δομή του φακέλου

```
notebooks/              τα 8 εκτελεσμένα notebooks, με τα outputs τους
report/                 η έκθεση, KPCA_LDA_Report.pdf (10 σελίδες)
results/tables/         οι πίνακες του notebook 12 και οι προβλέψεις στο test (partB_test_predictions.csv)
results/figures/        τα σχήματα του notebook 12
results/experiments/    οι μετρήσεις (CSV) και οι επιλογές (JSON) κάθε notebook, σε υποφακέλους 08–11b
```
