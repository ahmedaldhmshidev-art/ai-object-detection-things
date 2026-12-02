# Object Detection

<div dir="rtl">

## نظرة عامة

مشروع تطبيقي لاكتشاف الكائنات في الصور باستخدام <span dir="ltr">**Python**</span> و<span dir="ltr">**OpenCV**</span>، بالاعتماد على نموذج <span dir="ltr">**SSD MobileNet V3**</span> المدرب مسبقا على مجموعة بيانات <span dir="ltr">**COCO**</span>.

يهدف المشروع إلى اكتشاف الكائنات الموجودة داخل الصور والتعرف عليها، مع تحديد مواقعها عبر إطارات محيطة (<span dir="ltr">Bounding Boxes</span>) وإظهار أسماء الفئات المكتشفة.

---

## التقنيات والموارد المستخدمة

- <span dir="ltr">Python</span>
- <span dir="ltr">OpenCV (`cv2.dnn`)</span>
- نموذج <span dir="ltr">SSD MobileNet V3</span> المدرب مسبقا
- مجموعة بيانات <span dir="ltr">COCO Dataset</span>

---

## صور المشروع

| الصورة الأصلية (<span dir="ltr">Input Image</span>) | نتيجة الاكتشاف (<span dir="ltr">Detection Result</span>) |
| :---: | :---: |
| <img src="img/img4.jpg" width="260" alt="Input Image" /><br /><sub>الصورة قبل تنفيذ الكشف</sub> | <img src="img/img%20detection%20things.png" width="260" alt="Detection Result" /><br /><sub>الكائنات المحددة بالإطارات وأسماء الفئات</sub> |

---

## طريقة العمل

1. تحميل الصورة المدخلة باستخدام مكتبة <span dir="ltr">OpenCV</span>.
2. تحميل أوزان وبنية نموذج <span dir="ltr">SSD MobileNet V3</span> وقائمة فئات <span dir="ltr">COCO</span>.
3. تجهيز الصورة ومعالجتها مسبقا لتتوافق مع مدخلات الشبكة العصبية.
4. تمرير الصورة عبر النموذج لاكتشاف الكائنات ومطابقتها مع فئات <span dir="ltr">COCO</span>.
5. رسم إطارات التحديد (<span dir="ltr">Bounding Boxes</span>) وعرض أسماء الكائنات على الصورة الناتجة.

---

## هيكلية المشروع

</div>

```text
Object-Detection/
├── cod/
│   ├── cod.py
│   └── ex.py
├── img/
│   ├── img4.jpg
│   └── img detection things.png
├── pages/
│   ├── frozen_inference_graph.pb
│   ├── nameThengs.names
│   └── ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt
├── presentation/
│   └── Project_Presentation.pptx
└── README.md
```

<div dir="rtl">

---

## التثبيت والتشغيل

1. تثبيت مكتبة <span dir="ltr">OpenCV</span>:
   ```bash
   pip install opencv-python
   ```
2. تشغيل السكربت الرئيسي:
   ```bash
   python cod/cod.py
   ```

**ملاحظة:** تأكد من صحة المسارات المؤدية إلى ملفات النموذج في مجلد <span dir="ltr">`pages/`</span> والصورة في مجلد <span dir="ltr">`img/`</span> قبل التشغيل.

---

## العرض التقديمي

يمكن استعراض تفاصيل المشروع وشرح آلية عمله عبر ملف العرض التقديمي:

- <span dir="ltr">[View Project Presentation](presentation/Project_Presentation.pptx)</span>

---

## المطور

**Ahmed Ali Aldhmshi**  
<span dir="ltr">Computer Science Graduate | Junior Developer</span>

</div>

---

<div dir="ltr">

## Overview

A computer vision project built with **Python** and **OpenCV** using the pre-trained **SSD MobileNet V3** model trained on the **COCO** dataset.

The project detects and identifies objects within images, highlighting their locations with **bounding boxes** and displaying their predicted class labels.

---

## Technologies & Resources

- Python
- OpenCV (`cv2.dnn`)
- Pre-trained **SSD MobileNet V3** model
- **COCO Dataset**

---

## Screenshots

| Input Image | Detection Result |
| :---: | :---: |
| <img src="img/img4.jpg" width="260" alt="Input Image" /><br /><sub>Original image before detection</sub> | <img src="img/img%20detection%20things.png" width="260" alt="Detection Result" /><br /><sub>Detected objects with bounding boxes and labels</sub> |

---

## How It Works

1. Load the input image using **OpenCV**.
2. Load the **SSD MobileNet V3** model files and **COCO** class labels.
3. Preprocess the image into the input format expected by the detection network.
4. Run inference to detect objects and map predictions to **COCO** classes.
5. Render bounding boxes and object names on the output image.

---

## Project Structure

</div>

```text
Object-Detection/
├── cod/
│   ├── cod.py
│   └── ex.py
├── img/
│   ├── img4.jpg
│   └── img detection things.png
├── pages/
│   ├── frozen_inference_graph.pb
│   ├── nameThengs.names
│   └── ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt
├── presentation/
│   └── Project_Presentation.pptx
└── README.md
```

<div dir="ltr">

---

## Installation & Run

1. Install **OpenCV**:
   ```bash
   pip install opencv-python
   ```
2. Run the project script:
   ```bash
   python cod/cod.py
   ```

Ensure the model assets under `pages/` and sample image under `img/` match the paths referenced in the script.

---

## Project Presentation

View the project slides and walkthrough:

- [View Project Presentation](presentation/Project_Presentation.pptx)

---

## Developer

**Ahmed Ali Aldhmshi**  
Computer Science Graduate | Junior Developer

</div>
