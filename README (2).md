# مشروع تعلم الآلة (ML-Capstone-Project)

يهدف هذا المشروع إلى تطبيق خط أنابيب تعلم الآلة الكامل باستخدام مجموعة بيانات California Housing. يتضمن المشروع مراحل إعداد البيئة، جمع البيانات ومعالجتها، بناء نماذج الانحدار والتصنيف والتجميع، وتقييم هذه النماذج، وأخيرًا إعداد تقرير شامل يوثق جميع الخطوات والنتائج.

## هيكل المشروع

```
ML-Capstone-Project/
├── data/
│   ├── raw_data.csv
│   └── processed_data.csv
├── notebooks/
│   ├── data_processing.py
│   └── model_implementation.py
├── results/
│   ├── correlation_heatmap.png
│   ├── target_distribution.png
│   ├── confusion_matrix.png
│   ├── elbow_method.png
│   └── clusters_visualization.png
├── README.md
└── project_report.pdf
```

## المتطلبات

*   Python 3.x
*   المكتبات:
    *   `pandas`
    *   `numpy`
    *   `scikit-learn`
    *   `matplotlib`
    *   `seaborn`

يمكن تثبيت المكتبات باستخدام الأمر التالي:

```bash
sudo pip3 install pandas numpy scikit-learn matplotlib seaborn
```

## كيفية التشغيل

1.  **استنساخ المستودع:**
    ```bash
    git clone <رابط مستودع GitHub الخاص بك>
    cd ML-Capstone-Project
    ```

2.  **إعداد البيئة وتثبيت المتطلبات:**
    ```bash
    # إذا لم تكن مثبتة بالفعل
    sudo pip3 install pandas numpy scikit-learn matplotlib seaborn
    ```

3.  **معالجة البيانات:**
    قم بتشغيل ملف `data_processing.py` لتحميل البيانات، إجراء التحليل الاستكشافي، والمعالجة المسبقة.
    ```bash
    python3 notebooks/data_processing.py
    ```
    سيقوم هذا بإنشاء ملفات `raw_data.csv` و `processed_data.csv` في مجلد `data/`، بالإضافة إلى رسوم بيانية في مجلد `results/`.

4.  **بناء النماذج وتقييمها:**
    قم بتشغيل ملف `model_implementation.py` لتطبيق نماذج الانحدار والتصنيف والتجميع وتقييمها.
    ```bash
    python3 notebooks/model_implementation.py
    ```
    سيقوم هذا بإنشاء رسوم بيانية إضافية في مجلد `results/`.

5.  **عرض التقرير:**
    يمكنك عرض التقرير الشامل للمشروع في ملف `project_report.pdf`.

## تقرير المشروع

يمكن العثور على التقرير الكامل للمشروع، والذي يوثق جميع الخطوات والنتائج والتحليلات، في [project_report.pdf](project_report.pdf).

## رابط Google Colab (مثال)

[https://colab.research.google.com/drive/1NT8_nqA1TEUvg0UZRY2zVIz7OJoFNcK8]

---
