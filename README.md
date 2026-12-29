# Εργασίες στην Υπολογιστική Νοημοσύνη – Στατιστική Μάθηση

Σε αυτό το repository ανεβάζω τις εργασίες μου για το μάθημα «Υπολογιστική Νοημοσύνη – Στατιστική Μάθηση» (ΠΜΣ, Α.Π.Θ., 2026). Κάθε εργασία έχει τον δικό της φάκελο, με την έκθεση, τα εκτελεσμένα notebooks και τα αποτελέσματά της.

| | Εργασία | Έκθεση | Notebooks | Περιγραφή |
|---|---|---|---|---|
| **Α** | Support Vector Machines | [PDF](part_A_SVM/report/SVM_Report.pdf) | [01–07](part_A_SVM/notebooks) | [README](part_A_SVM/README.md) |
| **Β** | Kernel PCA + LDA, σύγκριση με SVM, 1-NN και NCC | [PDF](part_B_KPCA_LDA/report/KPCA_LDA_Report.pdf) | [08–12](part_B_KPCA_LDA/notebooks) | [README](part_B_KPCA_LDA/README.md) |

Οι δύο εργασίες χρησιμοποιούν τα ίδια δεδομένα (**CIFAR-10** και **EA SPORTS FC 27**) και τα ίδια splits, οπότε τα αποτελέσματά τους συγκρίνονται άμεσα. Γι' αυτό η αρίθμηση των notebooks και των ερευνητικών ερωτημάτων συνεχίζει από την Α στη Β.

## Πώς να δείτε τις εργασίες

1. **Έκθεση.** Είναι το καλύτερο σημείο εκκίνησης. Ανοίγει στον browser από τους συνδέσμους του πίνακα.
2. **Notebooks.** Είναι αποθηκευμένα με όλα τα outputs τους, άρα διαβάζονται στο GitHub χωρίς εκτέλεση. Αν κάποιο δεν εμφανιστεί, ανοίγει με επικόλληση του συνδέσμου του στο [nbviewer](https://nbviewer.org).
3. **Αποτελέσματα.** Οι πίνακες (CSV) και τα σχήματα βρίσκονται στον φάκελο `results/` κάθε εργασίας.
4. **Επανεκτέλεση.** Τα notebooks τρέχουν στο Kaggle (CPU). Τα απαιτούμενα inputs και οι χρόνοι αναφέρονται στο README κάθε εργασίας.

Για να τα κατεβάσετε όλα μαζί: **Code → Download ZIP**, ή

```bash
git clone https://github.com/nikts27/statistical-learning-projects.git
```

## Οι εργασίες με λίγα λόγια

**Εργασία Α – SVM.** Πώς επηρεάζουν ο πυρήνας, η κανονικοποίηση, η αναπαράσταση και το μέγεθος των δεδομένων την ακρίβεια και το κόστος των SVM; Στο CIFAR-10 οι μη γραμμικοί πυρήνες κερδίζουν πάνω από 13 μονάδες έναντι του γραμμικού, ενώ στο FC 27 οι τρεις πυρήνες δεν διαφέρουν στατιστικά.

**Εργασία Β – KPCA+LDA.** Ήταν αυτά τα ευρήματα ιδιότητες των δεδομένων ή του SVM; Αντικαθιστούμε το SVM με δική μας υλοποίηση της KPCA και της LDA, ακολουθούμενη από απλούς ταξινομητές. Η ίδια μεγάλη διαφορά ανάμεσα στα δύο datasets εμφανίζεται ξανά. Με 9 και 11 χαρακτηριστικά φτάνουμε περίπου μία μονάδα κάτω από το καλύτερο SVM, χωρίς να το ξεπερνάμε.

| Ακρίβεια στο test set | CIFAR-10 | FC 27 |
|---|---|---|
| Nearest Class Centroid (Α) | 27,7% | 59,7% |
| 1-NN (Α) | 35,4% | 64,4% |
| Γραμμικό SVM (Α) | 42,4% | **76,3%** |
| Πολυωνυμικό SVM (Α) | 55,9% | **76,3%** |
| RBF SVM (Α) | **57,0%** | 76,2% |
| RBF KPCA+LDA με NCC (Β) | 55,4% | 74,3% |
| RBF KPCA+LDA με 51-NN (Β) | 55,9% | 75,3% |

## Δομή

```
README.md               αυτό το αρχείο
requirements.txt        εκδόσεις βιβλιοθηκών (κοινές)
part_A_SVM/             Εργασία Α
├── README.md
├── notebooks/          01–07
├── report/             η έκθεση (SVM_Report.pdf)
└── results/            πίνακες και σχήματα
part_B_KPCA_LDA/        Εργασία Β
├── README.md
├── notebooks/          08–12
├── report/             η έκθεση (KPCA_LDA_Report.pdf)
└── results/            πίνακες, σχήματα και αποτελέσματα ανά notebook
```

Το release [`v1.0-submission`](https://github.com/nikts27/statistical-learning-projects/releases/tag/v1.0-submission) περιέχει την Εργασία Α όπως υποβλήθηκε, με την αρχική δομή φακέλων.

## Δεδομένα και άδεια

Τα datasets δεν περιλαμβάνονται στο repository:
- CIFAR-10: https://www.cs.toronto.edu/~kriz/cifar.html
- EA SPORTS FC 27 Player Ratings: https://www.kaggle.com/datasets/mikedpad/ea-sports-fc27-player-ratings

Ο κώδικας διατίθεται με άδεια MIT ([LICENSE](LICENSE)).
