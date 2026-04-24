#  Customer Churn Dataset Versioning using DVC

##  Objective

To implement **dataset versioning** using **Git and DVC (Data Version Control)**.

---

##  Tools Used

* Git
* DVC

---

##  Project Structure

```
churn-dvc-pipeline/
│
├── .dvc/                         # DVC configuration
├── .dvcignore
├── .gitignore
├── Telecom Customer Churn.csv.dvc   # Dataset tracked by DVC
└── README.md
```

---

##  Steps Performed

### 1. Initialize Git and DVC

```
git init
dvc init
```

---

### 2. Add Dataset to DVC

```
dvc add "Telecom Customer Churn.csv"
git add .
git commit -m "Track dataset using DVC"
```

---

### 3. Configure DVC Remote Storage

```
mkdir dvc-storage
dvc remote add -d myremote ./dvc-storage
dvc push
```

---

### 4. Create Dataset Version 2

* Modified dataset (added/edited rows)

```
dvc add "Telecom Customer Churn.csv"
git add .
git commit -m "Updated dataset version 2"
dvc push
```

---

### 5. Switch Between Versions

```
git checkout <commit_id>
dvc pull
```

---

##  Versioning Demonstration

* **Version 1:** Original dataset
* **Version 2:** Modified dataset

DVC tracks dataset changes efficiently without storing large files in Git.

---

##  Key Concepts

* Git tracks **code and metadata (.dvc files)**
* DVC tracks **large datasets**
* Dataset files are **not uploaded to GitHub**
* Versioning allows reproducibility and rollback

---

##  Result

Successfully implemented:

* Dataset versioning
* Multiple dataset versions
* Version switching using Git + DVC

---

##  Conclusion

This project demonstrates how DVC integrates with Git to manage datasets efficiently, which is an essential concept in **MLOps workflows**.
